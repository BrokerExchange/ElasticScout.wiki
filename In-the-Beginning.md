# ElasticScout for Laravel with Scout


## SETUP

**Add elasticsearch, laravel scout, and elasticscout**

add to composer.json...

        "elasticsearch/elasticsearch": "5.1.*",
        "laravel/scout": "3.0.*",
        "brokerexchange/elasticscout": "3.0.*"

run updates

        composer update

add provider to your ./config/app.php

		/*
		 * Package Service Providers...
		 */
		Laravel\Scout\ScoutServiceProvider::class,
                ElasticScout\ElasticScoutServiceProvider::class,

add provider to your ./app/Providers/AppServiceProvider.php register method

        $this->app->bind('Elasticsearch\Client', function () {
            return  \Elasticsearch\ClientBuilder::create()->setHosts(config('scout.elastic.hosts',['localhost:9200']))->build();
        });

elastic config is not in the scout config by default so you will need to 
publish the configs so you can update scout elasticsearch hosts

        php artisan vendor:publish

then add elastic to the ./config/scout.php , note that this is comma separated list of hosts that is exploded into an array...

	/*
	|--------------------------------------------------------------------------
	| Elasticsearch Configuration
	|--------------------------------------------------------------------------
	|
	| Here you may configure your Elasticsearch settings.
	|
	*/
    'elastic' => [
	    'hosts' => explode(',',env('ELASTICSEARCH_HOST','localhost:9200'))
    ],

also set the default driver to elastic!!

    'driver' => env('SCOUT_DRIVER', 'elastic'),


then you may use the environment variable to config the hosts for production or other servers...
add this to your .env
  
    ELASTICSEARCH_HOST="localhost:9200"
    SCOUT_DRIVER=elastic

Or multiple hosts in your .env file....

    ELASTICSEARCH_HOST="localhost:9200,otherhost:9200,thirdhost:9200"
    SCOUT_DRIVER=elastic


## USE -- database migration

example migration with an elasticsearch indices setup...
    <?php

	use Illuminate\Database\Schema\Blueprint;
	use Illuminate\Database\Migrations\Migration;
	//use Illuminate\Support\Facades\Storage;

	class CreateArticlesTable extends Migration
	{
	    /**
	     * Run the migrations.
	     *
	     * @return void
	     */
	    public function up()
	    {
	        Schema::create('articles', function (Blueprint $table) {
	            $table->increments('id');
	            $table->integer('user_id')->unsigned()->index();
	            $table->integer('category_id')->unsigned()->index();
	            $table->string('title')->unique();
	            $table->string('banner')->nullable();
	            $table->string('thumbnail')->nullable();
	            $table->text('script')->nullable();
	            $table->text('summary');
	            $table->longText('body');
	            $table->string('slug')->unique();
	            $table->timestamp('published_at')->nullable();
	            $table->timestamps();
	        });

	        app('Elasticsearch\Client')->indices()->putTemplate([
	            'name' => 'articles',
	            'order' => 1,
	            'body' => [
	                'template' => 'articles',
	                'mappings' => [
	                    'doc' => [
	                        'properties' => [
	                            'title' => [
	                                'type' => 'text',
	                                'fields' => [
	                                    'keyword' => [
	                                        'type' => 'keyword',
	                                    ],
	                                    'autocomplete' => [
	                                        'type' => 'text',
	                                        'analyzer' => 'autocomplete',
	                                        'search_analyzer' => 'autocomplete_search',
	                                    ],
	                                ],
	                            ],
	                            'published_at' => [
	                                'type' => 'date',
	                                'format' => 'yyyy-MM-dd HH:mm:ss',
	                            ]
	                        ],
	                    ],
	                ],
	                'settings' =>[
	                    'index' => [
	                        'analysis' => [
	                            'analyzer' => [
	                                'autocomplete' => [
	                                    'tokenizer' => 'autocomplete',
	                                    'filter' => [
	                                        'lowercase',
	                                    ],
	                                ],
	                                'autocomplete_search' => [
	                                    'tokenizer' => 'lowercase',
	                                ],
	                            ],
	                            'tokenizer' => [
	                                'autocomplete' => [
	                                    'type' => 'edge_ngram',
	                                    'min_gram' => 1,
	                                    'max_gram' => 15,
	                                    'token_chars' => [
	                                        'letter'
	                                    ]
	                                ]
	                            ]
	                        ],
	                    ],
	                ],
	            ],
	        ]);
	    }

	    /**
	     * Reverse the migrations.
	     *
	     * @return void
	     */
	    public function down()
	    {
	        Schema::dropIfExists('articles');
	        Storage::disk('public')->deleteDirectory('banners');
	        Storage::disk('public')->deleteDirectory('thumbnails');
	        app('Elasticsearch\Client')->indices()->deleteTemplate([
	            'name' => 'articles'
	        ]);

	        app('Elasticsearch\Client')->indices()->delete([
	            'index' => 'articles'
	        ]);

	    }
	}

## USE -- autocomplete search example

<?php

	namespace App\Http\Controllers;

	use App\Article;
	use App\Category;
	use Illuminate\Http\Request;
	use Elasticsearch\Common\Exceptions\Missing404Exception;

	/**
	 * Class SearchController
	 * @package App\Http\Controllers
	 */
	class SearchController extends Controller
	{

	    /**
	     * @param Request $request
	     * @param Article $article
	     * @param Category $category
	     * @return \Illuminate\Contracts\View\Factory|\Illuminate\View\View
	     */
	    public function index(Request $request,Article $article,Category $category)
	    {
	        try
	        {
	            //build query
	            $builder = $article->search($request->input('query'))->where('published', 1)->orderBy('published_at','desc');

	            if($request->has('tags')) {
	                $tags = collect($request->input('tags'))->values()->toArray();
	                $builder->where('tags.slug',(Array) $tags);
	            }

	            //set category filter
	            if($category->exists) {
	                $builder->where('category.id',$category->id);
	            }

	            //execute query
	            $articles = $builder->paginate();

	        } catch (Missing404Exception $e) {
	            $articles = collect([]);
	        }

	        $categories = Category::all()->filter(function($category) {
	            return $category->articles->count();
	        });

	        return view('articles',compact('articles','categories','category'));
	    }

	    public function autocomplete(Request $request,Article $article)
	    {

	        if($request->has('q'))
	        {
	            try
	            {
	                $results = app('Elasticsearch\Client')->search([
	                    '_source' => ['title', 'slug', 'summary'],
	                    'index' => $article->searchableAs(),
	                    'type' => 'doc',
	                    'body' => [
	                        'query' => [
	                            'match' => [
	                                'title.autocomplete' => [
	                                    'query' => $request->input('q'),
	                                    'operator' => 'and',
	                                ]
	                            ]
	                        ]
	                    ],
	                    'size' => 5,
	                ]);

	                return collect($results['hits']['hits'])->map(function ($result)
	                {
	                    return [
	                        'title' => $result['_source']['title'],
	                        'slug' => $result['_source']['slug'],
	                        'summary' => strip_tags($result['_source']['summary'])
	                    ];
	                });
	            } catch(\Exception $e) {
	                return response()->json(['error' => $e->getMessage()],500);
	            }

	        } else {
	            return [];
	        }

	    }
	}

 ## USE -- importing data
