* [Setup using single file installer](https://github.com/iluminar/goodwork/wiki/Installation#setup-using-single-file-installer)
* [Setup using Docker manually](https://github.com/iluminar/goodwork/wiki/Installation#setup-using-docker-manually)
* [Shortcuts for running command in Docker](https://github.com/iluminar/goodwork/wiki/Installation#shortcuts-for-running-command)
* [Setup manually (if you're not using docker)](https://github.com/iluminar/goodwork/wiki/Installation#setup-manually-if-youre-not-using-docker)



# Setup using single file installer

> Docker & Docker Compose must be installed

1. Clone the repository

```
// using ssh
git clone -b {version} git@github.com:iluminar/goodwork.git
// replace {version} with a version number, e.g: git clone -b v0.12 git@github.com:iluminar/goodwork.git

// or you can use https
git clone https://github.com/iluminar/goodwork.git

cd goodwork
```

2. Copy `.env` from `.env.example`

```
cp .env.example .env
```

3. Define environment variable

Set app port, db credentials and mail driver credentials in `.env` file. Also provide `SSL_CERT_DOMAIN`(your domain) and `SSL_CERT_DIR`(directory of your ssl certificates file) values for ssl setup.(Not needed for local development)

4. Run the installer

Set permission

```bash
sudo chmod +x install.sh
```

Then run installer file.

```bash
./install.sh
```

You'll get a prompt. For production environment press y and for local development press n

```bash
Install for production environment? (Y/n):
```

> To stop server: `./cmd stop` & to start server `./cmd start`


Login Credentials for Admin User
`email: admin@example.com`
`password: secret`

Change the credentials from user account page after login



***



# Setup using Docker manually

> Docker & Docker Compose must be installed

1. Clone the repository

```
// using ssh
git clone -b {version} git@github.com:iluminar/goodwork.git
// replace {version} with a version number, e.g: git clone -b v0.12 git@github.com:iluminar/goodwork.git

// or you can use https
git clone -b {version} https://github.com/iluminar/goodwork.git
// replace {version} with a version number, e.g: git clone -b v0.12 https://github.com/iluminar/goodwork.git

cd goodwork
```

2. Copy `.env` from `.env.example`

```
cp .env.example .env
```

3. Add value to below environment variables

`APP_PORT=` (whatever port you want to run the app)

`DB_HOST=db` (Value should be `db`)

`DB_DATABASE=` (Add value as you wish)

`DB_USERNAME=` (Add value as you wish)

`DB_PASSWORD=` (Add value as you wish)

`DB_ROOT_PASSWORD=` (Add value as you wish)

`REDIS_HOST=redis` (Value should be `redis`)


4. Build php image

```
./cmd build php
```

4. Install laravel dependencies

```
./cmd composer install
```

5. Run below command to start app server for the first time

```
./cmd up -d
```

6. Generate a app key

```
./cmd art key:generate
```

7. Migrate db & seed

```
./cmd art migrate --seed
```

Visit `localhost:port` in your browser to visit the app
> replace port with your `APP_PORT` variable

8. To stop the app server

```
./cmd stop
```

P.S: Once application is setup, whenever you want to start the server (if it is stopped) run below command

```
./cmd start
```


***
# Shortcuts for running command


* To run a artisan command

```
./cmd art "your command"
```

* To run a composer command

```
./cmd composer "your command"
```

* To run a phpunit command

```
./cmd test "your command"
```

* To run a mysql command

```
./cmd mysql "your command"
```




***



# Setup Manually (if you're not using docker)

> It is recommended to use single file installer with docker.

[Fork the repo if you are outside collaborator https://github.com/iluminar/goodwork. ]

#### Clone the project to your local pc

``` bash
// using ssh
git clone -b {version} git@github.com:iluminar/goodwork.git
// replace {version} with a version number, e.g: git clone -b v0.12 git@github.com:iluminar/goodwork.git

// or you can use https
git clone -b {version} https://github.com/iluminar/goodwork.git
// replace {version} with a version number, e.g: git clone -b v0.12 https://github.com/iluminar/goodwork.git
```
for outside collaborator

``` bash
$ git clone -b {version} git@github.com:{yourusername}/goodwork.git
```

#### Configure remotes:

``` bash
$ cd goodwork
$ git remote add origin git@github.com:iluminar/goodwork.git
```

#### Setup application

``` bash
$ git checkout master # use dev branch for local development
$ git pull origin master # use dev branch for local development
$ composer install
$ cp .env.example .env
$ php artisan key:generate
$ php artisan storage:link
$ php artisan migrate --seed
$ php artisan passport:install
$ npm install
```

#### Run Redis server

``` bash
// install redis on your machine
$ wget http://download.redis.io/redis-stable.tar.gz
$ tar xvzf redis-stable.tar.gz
$ cd redis-stable
$ make
// run redis server
$ redis-server
```

#### Run Laravel Websocket Server

``` bash
$ php artisan websocket:serve
```

#### Run Queue worker

``` bash
$ php artisan queue:work redis --sleep=1 --tries=1
```