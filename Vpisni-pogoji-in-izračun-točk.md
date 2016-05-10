## VPISNI POGOJI:

Vsak študijski program ima vsaj en vpisni pogoj. Vpisni pogoj so med seboj v ALI relaciji.
Primer za študijski program Računalništvo in informatika UN:

* 1.vpisni pogoj:

  Splošna matura

V bazi:

        DB::table('vpisni_pogoj')->insert([
            'id_programa' => '838',
            'vnos_veljaven' => '1',
            'splosna_matura' => '1',
            'poklicna_matura' => '0',
        ]);

//id_elementa je prazen!

//838 je id programa Računalništvo in informatika UN

* 2.vpisni pogoj:

  Poklicna matura + fizika na maturi

V bazi:

        DB::table('vpisni_pogoj')->insert([
            'id_programa' => '838',
            'vnos_veljaven' => '1',
            'splosna_matura' => '0',
            'poklicna_matura' => '1',
            'id_elementa' => 'L411'
        ]);

//id_elementa predstavlja id fizike na poklicni maturi

* 3.vpisni pogoj:

  Poklicna matura + matematika na maturi

* 4.vpisni pogoj:

  Poklicna matura + računalništvo na maturi

En kandidat, ki se vpisuje na RI-UN, izbira med temi pogoji.

Največje število kriterijev posameznega pogoja je 3, primer:
Dramska igra (AGRFT) ima

1) splošna matura + preizkus sposobnosti

2) poklicna matura + preizkus sposobnosti + umetnostna zgodovina na maturi

V ta namen ima entiteta Vpisni pogoj še eno polje; id_elementa2. Ta je seveda lahko prazen.

Posebnost je še program Gozdarstvo in obnovljivi viri, kjer vpisni pogoji zgledajo takole:

        DB::table('vpisni_pogoj')->insert([
            'id_programa' => '776',
            'vnos_veljaven' => '1',
            'splosna_matura' => '1',
            'poklicna_matura' => '0',
        ]);

        DB::table('vpisni_pogoj')->insert([
            'id_programa' => '776',
            'vnos_veljaven' => '1',
            'splosna_matura' => '0',
            'poklicna_matura' => '0',
            'id_poklica' => '51001',
            'id_elementa' => 'L421'    
        ]);

Pogoja sta namreč:

1) splošna matura

2) poklic gozdarski tehnik (torej poklicna maturi na točno tem programu) + predmet biologija na maturi

Tukaj je torej id_poklica alternativa splošni / poklicni maturi ! Gre za točno določeno poklicno maturo.
Kriterij, ki se nanaša na ta pogoj, to vidi kot poklicno maturo.


## DELEŽ POSAMEZNIH ELEMENTOV:

Vsak vpisni pogoj ima vsaj en Kriterij (entiteta). 
Primer: 

1.vpisni pogoj pri RI-UN ima 2 vrstici v tabeli Kriterij:

        DB::table('kriterij')->insert([
            'id_pogoja' => '1',
            'vnos_veljaven' => '1',
            'ocene_34_letnika' => '1',
            'utez' => '0.4'
        ]);

        DB::table('kriterij')->insert([
            'id_pogoja' => '1',
            'vnos_veljaven' => '1',
            'maturitetni_uspeh' => '1',
            'utez' => '0.6'
        ]);

Zgornja dva izseka povesta, da se za kandidata, ki se je vpisal s splošno maturo (1.vpisni pogoj (id = 1)), pri izračunu točk upošteva 40% iz ocen 3. in 4.letnika in pa 60% maturitetnega uspeha.
2.vpisni pogoj (poklicna matura + fizika) pa ima 3 kriterije (maturitetni uspeh, ocene 3. in 4.letnika in pa ocena iz fizike na poklicni maturi). Naslednji trije ukazi enostavno ignorirajo stolpce, ki jih ne potrebujejo.


        DB::table('kriterij')->insert([
            'id_pogoja' => '2',
            'vnos_veljaven' => '1',
            'ocene_34_letnika' => '1',
            'utez' => '0.4'
        ]);
//ignorira stolpca maturitetni_uspeh in id_elementa

        DB::table('kriterij')->insert([
            'id_pogoja' => '2',
            'vnos_veljaven' => '1',
            'maturitetni_uspeh' => '1',
            'utez' => '0.5'
        ]);
//ignorira stolpca ocene_34_letnika in id_elementa

        DB::table('kriterij')->insert([
            'id_pogoja' => '2',
            'vnos_veljaven' => '1',
            'id_elementa' => 'L411',
            'utez' => '0.1'
        ]);
//ignorira ocene_34_letnika in maturitetni_uspeh
