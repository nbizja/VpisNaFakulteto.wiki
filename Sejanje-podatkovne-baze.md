Za polnjenje podatkovne baze moramo zložiti datoteke s podatki v `VpisNaFakulteto/database/seeds/sifranti`.

Pri pripravi podatkovnih datotek moramo biti pozorni, da so njihova imena takšna kot so imena tabel v podatkovni bazi. Začetna vrstica vsake podatkovne datoteke mora biti glava tabele. Imena stolpcev v podatkovni datoteki se morajo točno ujemati z imeni stolpcev v tabeli.

Ko so podatkovne datoteke pripravljene, lahko v glavnem imeniku (`VpisNaFakulteto`) poženemo sejanje baze z ukazom:

    php artisan db:seed
