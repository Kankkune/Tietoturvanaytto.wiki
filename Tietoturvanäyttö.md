# Tehtävä 1

Luo hakemistopalveluun uudet käyttäjät ja ryhmät, joiden tiedot löytyvät Excel-taulukosta Käyttäjät.xlsx Luo hakemisto Tietokantaprojekti AD-koneen levylle ja anna Tukipalvelut-ryhmän jäsenille luku-, kirjoitus- ja muokkausoikeudet (ei poisto-oikeutta). Dokumentoi tehdyt käyttäjätilit, ryhmät ja hakemisto-oikeudet.


Ensimäisenä luotiin henkilöille käyttäjätilit csv-tiedostosta scriptillä:


``
$Tiedosto = Import-CSV -Delimiter ";" -Encoding Default C:\Users\mika.vainio.adm\Documents\käyttäjät.csv

$Salasana = ConvertTo-SecureString "Q2werty" -AsPlainText -Force

$Tiedosto | New-ADUser -AccountPassword $Salasana -Enabled 1 -ChangePasswordAtLogon 1
``

GivenName	Surname	SamAccountName	OU	Password	UserPrincipalName	Name
Jorma	Jokihurtta	JoJo	Tukipalvelut	Q2werty	   jojo@firma.intra	Jorma Jokihurtta
Kalle	Kaakkuri	KaKa	Tukipalvelut	Q2werty	   kaka@firma.intra	Kalle Kaakkuri
Lauri	Lammaspesin	LaLa	It	        Q2werty	   lala@firma.intra	Lauri Lammaspesin
Mirja	Milanova	MiMi	It	        Q2werty	   mimi@firma.intra	Mirja Milanova
Nina	Nihilstson	NiNi	Työnjohto	Q2werty	   nini@firma.intra	Nina Nihilstson
Olavi	Ornitolog	OlOr	Tukipalvelut	Q2werty	   olor@firma.intra	Olavi Ornitolog
Pertti	Perämurikka	PePe	Hallinto	Q2werty	   pepe@firma.intra	Pertti Perämurikka
Raili	Rakotulkki	RaRa	Toimitusjohtaja	Q2werty	   rara@firma.intra	Raili Rakotulkki


