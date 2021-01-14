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
`dnf update`. Käyttöjärjestelmä päivittyi versioon 8.3.2011. Käyttöjärjestelmäversion voi tarkastaa komennolla `cat /etc/centos-release`

Käyttöjärjestelmän päivityksen jälkeen päivitettiin VMWaren open-vm-tools komennolla `dnf install open-vm-tools`.

Uudelleenkäynnistyksen jälkeen palomuuriksi asennettiin Firewalld CentOS:n sovelluskaupasta.

Ennen Nginx asennusta päivitettiin DNF:n pekettirepositorio komennolla `dnf makecache`.

Itse Nginx asennettiin komennolla `dnf install nginx`.

Asennuksen valmistuttua tarkastettiin Nginxin tila komennolla `systemctl status nginx`. Koska Nginx on oletuksena kytketty pois päältä, oli se tälläkin kertaa tilassa "Inactive (dead)".
Nginx käynnistettiin komennolla `systemctl start nginx`.
Koska oletusasetuksilla Nginx ei käynnisty automaattisesti koneen käynnistyksen yhteydessä, asetettiin Nginx automaattisesti käynnistyväksi komennolla `systemctl enable nginxq`.

HTTP- ja HTTPS-liikenteen sallimiseksi avattiin palomuurista portit 80 ja 443, jotta Nginx:iin saadaan muodostettua yhteys. Liikenne sallittiin komennolla `firewall-cmd --add-service={http,https} --permanent`. Jotta muutos astuisi voimaan ajettiin komento `firewall-cmd --reload`, jotta palomuuri lataisi asetuksiin tehdyt muutokset.

Nginx:in toiminnan tarkastamiseksi täytyi ensin selvittää palvelimen ip-osoite, joka tehtiin komennolla `ip a`. Seuraavaksi ip-osoite syötettiin sekä virtuaalikoneen että fyysisen koneen internetselaimen osoitekenttään, jolloin saimme molemmilla laitteilla vastaukseksi Nginxin oletus aloitussivun.

