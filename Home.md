# install
```bash
git clone this repository
cd src
git clone your-laravel-repository
```

# prepare
```bash
docker-compose up -d
docker-compose exec myapp bash
cd ./your-repository
```
- copy .env.example as .env
- db connection setting
- mailhog setting

```bash
php artisan key:generate
php artisan migrate:fresh --seed
npm install
npm run build
```


