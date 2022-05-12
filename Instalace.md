Po stažení a rozbalení aktuálního [release](https://github.com/LIBCAS/hiko/releases/) je třeba:

* nainstalovat php závislosti

```sh
# vývojové prostředí
composer install

# produkční prostředí
composer install --no-dev
```

* vytvořit .env soubor a po vzoru .env.example doplnit konfiguraci

* vygenerovat APP_KEY

```sh
php artisan key:generate
```

* spustit migrace

```sh
php artisan migrate
```

***

* Aktuální realease obsahuje zkompilované assety, pokud neexistují, je potřeba nejprve nainstalovat npm závislosti

```sh
npm install
```

* a poté je vytvořit 

```sh
npm run production
```

***

* Prvního uživatele je možné vytvořit např. spuštěním tinkeru
```sh
php artisan tinker
```

* a vložením kódu s údaji o administrátorovi (defaultní heslo, které je poté třeba změnit už v administračním rozhraní, je 'password')

```sh
User::factory()->create([
    'name' => 'Jméno',
    'email' => 'email@example.com',
    'role' => 'admin',
]);
```

***

Podrobnější informace o konfiguraci jsou dostupné v [dokumentaci Laravelu 8](https://laravel.com/docs/8.x/configuration)


