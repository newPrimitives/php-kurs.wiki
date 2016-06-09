# Dokumentacija TODO aplikacije iz Lekcije 14
TODO aplikacija je zamisljena kao u Laravel framework i pokriva osnove stvari kao sto su instalacija composer-a, instalacija Laravel projekta, migracije, rute, blade, content layout, modele, controller-e, relacije izmedju modela te osnovnu CRUD funkcionalnost. 

### Instalacija Composer-a 
https://getcomposer.org/doc/00-intro.md

### Instalacija Laravel projekta 
composer create-project laravel/laravel blog "5.1.*"

### Podesavanje .env 


### Migracije i databaza 
php artisan make:migration create_tasks_table --create=tasks


public function up()
{
    Schema::create('tasks', function (Blueprint $table) {
        $table->increments('id');
        $table->string('name');
        $table->timestamps();
    });
}

php artisan migrate

### Modeli
php artisan make:model Task

### Rute 
/**
	 * Show Task Dashboard
	 */
    Route::get('/', function () {
        return view('tasks');
    });

    /**
     * Add New Task
     */
    Route::post('/task', function (Request $request) {
        //
    });

    /**
     * Delete Task
     */
    Route::delete('/task/{task}', function (Task $task) {
        //
    });

php artisan route:list

### Blade template 
