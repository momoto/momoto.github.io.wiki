CentOS Linux release 7.3.1611 (Core)

yum install git mariadb mariadb-server httpd
yum install php php-mbstring php-mysqlnd php-pdo php-xml

curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer


まず、マイグレーションを作成して、テーブルのスキーマを記述する。

# Creating Migration
php artisan make:migration create_users_table

シーダークラスを作る

# Creating Seeder
php artisan make:seeder UsersTableSeeder

// マイグレーション
php artisan migrate
// シーダーの実行
php artisan db:seed
// マイグレーションをロールバックしつつシーダーを実行
php artisan migrate:refresh --seed
php artisan migrate:rollback
php artisan migrate:reset

# Creating Controller
php artisan make:controller CustomerController --plain

# Creating model
php artisan make:model Task

# Creating FormRequest
php artisan make:request StoreBlogPostRequest

# マイグレーションで`failed to open stream: No such file or directory`が発生したら

composer dump-autoload

# つまづいたところ

- ヘルパー関数env()の第二引数はデフォルト値
- config/app.phpにはオブジェクトではなく配列を使う