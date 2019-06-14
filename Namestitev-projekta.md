
*[EclipsePHP](https://www.eclipse.org/downloads/packages/release/helios/sr2/eclipse-php-developers), 
*[Xamp](https://www.apachefriends.org/index.html)

Na začetku je potrebno obe zadevi uspešno namestiti na Vaš sistem.
V Eclipsu se odprete pogled GIT in klonirate projekt. Med kloniranjem je potrebno izbrati mapo ..\xampp\htdocs.
Po uspešnem kloniranju odprete PHP pogled Eclipsa in pod File/Import/Git/Projects from Git izberete kloniran projekt.

V naslednjem koraku je potrebno pognati program xamp-control (kateri se nahaja v xamp mapi) in klik na gumba Start ob storitvah Apache in MySQL. V primeru, da se MySQl ne obarva zeleno poskusite pod Services poiskati storitev MySQL Server in ga ročno ustavite ter poskusite ponovno.

V naslednjiem koraku odprete brskalnik in vpišete "localhost/phpmyadmin". V login strani napišete pod uporabniško ime "root", geslo pa pustite prazno. Nato na levi strani ustvarite novo bazo z imenom "baza", jo izberete in pod zavihkom Uvozi/Import izberete zadnjo verzijo datoteke baze ("baza.sql"), katera se nahaja v SQL mapi projekta. Lahko pa tudi odprtete dokument, kopirate celotno vsebino tega in prilepite v prazno polje pod zavihek SQL v phpMyAdmin ter klik na OK.

Dostop do strani je na povezavi "localhost/.../[ime-datoteke-projekta]/domov.php".


