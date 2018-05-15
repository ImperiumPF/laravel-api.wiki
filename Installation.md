Start by clonning the repository.
```bash
git clone https://github.com/ImperiumPF/laravel-api.git
```
Install dependencies
```bash
composer install
```
Create and edit the .env file
```bash
cp .env.example .env
nano .env
```
Generate the application and jwt keys
```bash
php artisan key:generate
php artisan jwt:generate
```
Do the migrations
```bash
php artisan migrate
```
Start the server
```bash
php artisan serve
```