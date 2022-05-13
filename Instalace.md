## Instalace

Po stažení a rozbalení aktuálního [release](https://github.com/LIBCAS/hiko/releases/) je třeba:

* nainstalovat php závislosti

```sh
# vývojové prostředí
composer install

# produkční prostředí
composer install --no-dev
```

* vytvořit .env soubor a po vzoru .env.example doplnit [konfiguraci](#konfigurace)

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

## Konfigurace

Podrobnější informace o konfiguraci jsou dostupné v [dokumentaci Laravelu 8](https://laravel.com/docs/8.x/configuration).

GEONAMES_USERNAME lze vygenerovat na [http://www.geonames.org/login](http://www.geonames.org/login).

SHOW_WATERMARK nastavuje, zda se ve veřejném api zobrazí vodoznaky.

MAIN_CHARACTER_ID je id identity. Pokud je nastavené, je možné pak exportovat dopisy určené pro tuto osobu nebo odeslané touto osobou.

METADATA_DEFAULT_LOCALE pro defaultní jazyk metadat.

Do složky storage/app/public/watermark je třeba nahrát vlastní vodoznak pojmenovaný logo.png (ve složce public je umístěné generické logo watermark-sample.png).
