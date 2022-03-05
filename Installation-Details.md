Code was tested in the using WAMP Apache v2.4.33, PHP v8.0.3 MySQL 5.7.21

### Installation Steps
1. `git clone git@github.com:public0/MGMovies.git`
2. `./composer.phar install` or `composer install` (if composer installed on local machine globally)
3. Project comes with an .env.example file, for the project to work either copy the contents of this file in a new .env file  
or rename the .env.example to .env  
4. app also caches results in Redis.
In case no Redis server is available run following commands (assuming docker is installed),  
currently if there's no Redis server available an exception will be thrown:  
`docker run --name rdb -p 6379:6379 redis`  
`docker exec rdb redis-cli`  
Redis connection details are set in the .env file in project root under REDIS_HOST, REDIS_PASSWORD, REDIS_PORT  
5. Create mysql database, ex. `CREATE DATABASE mgmovies;`
5. `php artisan migrate`
