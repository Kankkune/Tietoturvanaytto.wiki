# Tehtävä 2

Asenna OPNSense harjoitusverkkoon uusi CentOS 8 - NGINX web-palvelin. Siitä tulee julkinen www-palvelin. Dokumentoi palvelimen asetukset ja laadi yleisohje CentOS 8 NGINX -palvelimen ylläpitäjälle siitä, miten hän suorittaa ohjelmistopäivitysten tarkistuksen ja asentamisen. Ohjeessa on oltava vähintään CentOS:n ja Open VM Tools -ohjelmien päivitysohjeet. 


***
# Pohjustus

CentOS 8 asennuksessa käytettiin CentOS 8:n asennusmedian versiota 8.1.1911
Käyttäjätunnukseksi asetettiin kankkune
Käyttäjätunnuksen salasanaksi asetettiin Q2werty
Rootin salasanaksi asetettiin Q2werty

Ensimäisen asennuksen jälkeen avattiin terminaali ja kirjauduttiin root-tunnuksilla käyttäen komentoa `su -l`. Tällä vältytään turhilta salasanavahvistuksilta tulevien asennusten välissä.

 Kirjautumisen jälkeen tarkistettiin CentOS:n tarjolla olevat päivitykset komennolla
`dnf check-update`.

Koska päivityksiä oli tarjolla, asennettiin tuoreimmat päivitykset komennolla
`dnf update`. Käyttöjärjestelmä päivittyi versioon
Käyttöjärjestelmän päivityksen jälkeen päivitettiin VMWaren open-vm-tools komennolla `dnf install open-vm-tools`.

Uudelleenkäynnistyksen jälkeen palomuuriksi asennettiin Firewalld CentOS:n sovelluskaupasta.

Ennen Nginx asennusta päivitettiin DNF:n pekettirepositorio komennolla `dnf makecache`.

Itse Nginx asennettiin komennolla `dnf install nginx`.

Asennuksen valmistuttua tarkastettiin Nginxin tila komennolla `systemctl status nginx`. Koska Nginx on oletuksena kytketty pois päältä, oli se tälläkin kertaa tilassa "Inactive (dead)".
Nginx käynnistettiin komennolla `systemctl start nginx`.
Koska oletusasetuksilla Nginx ei käynnisty automaattisesti koneen käynnistyksen yhteydessä, asetettiin Nginx automaattisesti käynnistyväksi komennolla `systemctl enable nginxq`.

