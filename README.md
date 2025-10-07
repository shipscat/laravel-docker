# docker-laravel

Run docker and build:

docker compose up -d --build

Run command line in container:

docker compose run --rm php /bin/sh

Create laravel project via composer:

docker compose run --rm composer create-project laravel/laravel .

If access Forbidden:

docker compose run --rm php /bin/sh

and then - 

chown -R laravel:laravel /var/www/html

or

docker compose run --rm php chown -R laravel:laravel /var/www/html



##### Запуск Laravel + Inertia + Vue3 (vite dev mode)

# check if already launched
docker ps 

# launch docker containers
docker-compose up -d

# launch vite dev mode
docker compose run --rm --publish 5173:5173 npm run dev -- --host

# Build app before run in production
docker compose run --rm npm run build

# Work via Laravel artisan
docker compose run --rm artisan ...
