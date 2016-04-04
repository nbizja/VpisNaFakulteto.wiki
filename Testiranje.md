Testi se nahajajo v mapi tests. Potrudite se napisati test za vsak feature, ki ga naredite.

https://laravel.com/docs/5.2/testing
https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html

Zagon testov:
1.) SSH na virtualko + cd vpisnafakulteto
2.) poženite ukaz `vendor/phpunit/phpunit/phpunit`   (to bo pognalo vse teste)
2.1) Če želite testirati samo vaš class,   `vendor/phpunit/phpunit/phpunit --filter=ImeClassa`

Razlikujemo med integration testi in unit testi. Integration testi testirajo več stvari skupaj (primer LoginTest). V tem testu se testira cel proces prijave. Pri unit testih pa se testira posamezno funkcijo (primeri še pridejo).