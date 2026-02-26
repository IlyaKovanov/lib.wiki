## Documentation
[laravel 12](https://laravel.com/docs/12.x)


## Create project
```bash
composer create-project laravel/laravel my-project
# composer global require laravel/installer (laravel 12)
```

## Migrate
```bash
php artisan migrate
```
## Rollback
```bash
php artisan migrate:rollback
```
## Create controller
```bash
php artisan make:BlogController
```
## Для Resource контроллера
```bash
php artisan make:controller PostController --api --model=Post
Route::apiResource('posts', PostController::class);
```
Это создаст контроллер с готовыми методами:

index() - GET /api/posts

store() - POST /api/posts

show() - GET /api/posts/{post}

update() - PUT/PATCH /api/posts/{post}

destroy() - DELETE /api/posts/{post}

## Create model with migration
```bash
php artisan make:model Post -m
```

## Read/Retrieve
```php
# найти запись по id
$post = Post::find(1);
$phone = User::find(1)->phone;
$comment = Post::find(1)->comments()
    ->where('title', 'foo')
    ->first();

# искать в корзине
$post = Post::withTrashed()->find(1);

# вывести все записи
$posts = Post::all();

# выборка по условию
$posts = Post::where('is_published', 1)->get();
foreach ($posts as $post) {
    echo $post->title;
}
$posts = Post::with('comments')->get();
```

## Create
```php
# одна запись
Post::create([
  'title' => 'title',
  'content' => 'content',
  ...
]);

# много записей
foreach($posts as $post){
  Post::create($post);
}
```

## Update
```php
$post = Post::find(1);
$post->update([
  'title' => 'title',
  'content' => 'content',
  ...
]);

```

## Delete
```php
$post = Post::find(1);
$post->delete();

# soft delete
# добавить трэйт в модель use SoftDeletes
# добавить в миграцию $table->softDeletes
# восстановление $post->restore();
```

## firstOrCreate
```php
$post = Post::firstOrCreate(
  [
    'title' => 'text title'
  ],
  [
    'title' => 'text title',
    'content' => 'text content',
    ...
  ]
);
```

## updateOrCreate
```php
$post = Post::updateOrCreate(
  [
    'title' => 'text title'
  ],
  [
    'title' => 'text title',
    'content' => 'text content',
    ...
  ]
);
```

## Migration add column
```
php artisan make:migration add_column_description_to_posts_table
php artisan make:migration delete_column_description_to_posts_table
php artisan make:migration edit_column_description_to_posts_table
php artisan make:migration delete_table_from_db

# в файле миграции метод up 
$table->text('description')->nullable()->after('content');
$table->string('content')->change(); 
$table->renameColumn('content', 'post_content');

# в файле миграции метод down
$table->dropColumn('description');

# удаление таблицы
Schema::dropIfExists('posts');
```
