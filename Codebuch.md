# Codebuch für die Netzwerkanalyse zum Regierungskabinett

Ich untersuche das Grusel-Kabinett von Ulrich Siegmund in Sachsen-Anhalt. 

## Nodelist
id = Initialen des Vor- und Nachnamen, klein-geschrieben   
name = Vor- Und Nachname oder gängige Bezeichnung einer Organisation/Veranstaltung  
type = 1 = Person, 2 = Organisation oder ein Treffen/ Veranstaltung   
sex = 1 = weiblich, 2 = männlich   
party = Parteizugehörigkeit zum Zeitpunkt der Erhebung, cdu, afd, bsw, etc.  
birthyear = Geburtsjahr   
function = Kabinett_Siegmund - für alle Minister und die Pressesprecherin  


### Namens-Erklärungen:     
Potsdamer-Treffen: Remigrationstreffen in Potsdam  
HDJ: Heimattreue Deutsche Jugend e. V. (HDJ)   
Sezession: Magazin Sezession    
Junge Freiheit: Junge Freiheit Wochenblatt  
CDU: Christlich Demokratische Union (Partei)  
IB: Identitäre Bewegung    
VAG: ​Vereinigung Alter Gothen e.V
Pokerrunde: der innere Zirkel um Ulrich Siegmund    
Antaios: Antaios Verlag   
Junge Nationalisten: die Jugendorganisation der NPD


## Edgelist
from = Sendende ID ungerichtet  
to = Empfänger ungerichtet    
time = Zeitpunkt des Erstkontakt in Jahreszahlen, "0" steht für kein Zeitpunkt konnte erhoben werden  
relation = definiert die Art der Beziehung: 
- member (Mitgliedschaft)
- participant (Teilnehmender)
- leader (Verantwortlich)
- Justiziar (rechtliche Vertretung)

## Recherche
Die Recherche für dieses Netzwerk hat zwischen dem 19.12 und 23.12 stattgefunden und bezieht sich auf die angegebenen Quellen.     
Der Einfachheit halber, ist die Regierungssprecherin auch ein Teil des Kabinetts von Siegmund, obwohl sie verfassungsrechtlich nicht als Teil des Kabinetts gilt.     
Ich habe mir in der Recherche erst einen groben Überblick über das Thema verschafft und dann das Codebuch angegelegt. In extra Dokumenten haben ich meine Recherche zum Siegmund-Kabinett festgehalten, um anhand dessen die Edge- und Nodelist auszufüllen.  
Geprüft habe ich meine Listen mit Graphguard und Palladio.   
Veröffentlichungen von Akteuren in einem magazin oder einer Zeitschrift, etc. wurden mit dem Attribut “participant” gekennzeichnet.


### Quellen 
Zwischen 19.12 und 22.12 aufgerufen:

​[https://www.bundestag.de/abgeordnete/biografien/R/reichardt\_martin-1046710](https://www.bundestag.de/abgeordnete/biografien/R/reichardt_martin-1046710)​[https://www.bundestag.de/abgeordnete/biografien/R/reichardt\_martin-1046710](https://www.bundestag.de/abgeordnete/biografien/R/reichardt_martin-1046710)​  
​[https://www.belltower.news/nur-maenner-siegmunds-rechtsextremes-gruselkabinett-167773/](https://www.belltower.news/nur-maenner-siegmunds-rechtsextremes-gruselkabinett-167773/)​  
​[https://www.berliner-zeitung.de/autoren/sophie-marie-schulz-304024](https://www.berliner-zeitung.de/autoren/sophie-marie-schulz-304024)​  
[https://sezession.de/wp-content/uploads/2018/10/10-Thesen-Land-Wende-Sez-74.pdf](https://sezession.de/wp-content/uploads/2018/10/10-Thesen-Land-Wende-Sez-74.pdf)​  
[http://www.michael-beleites.de/Vita/Zeitschriftenbeitraege/2020-01-m-beleites-kehre.pdf](http://www.michael-beleites.de/Vita/Zeitschriftenbeitraege/2020-01-m-beleites-kehre.pdf)​  
[https://www.campact.de/blog/siegmunds-kabinett-diese-manner-regieren-jetzt-sachsen-anhalt-nothdurft-koehler-buettner-reichardt-kurth/](https://www.campact.de/blog/siegmunds-kabinett-diese-manner-regieren-jetzt-sachsen-anhalt-nothdurft-koehler-buettner-reichardt-kurth/)​  
[https://ostdeutscheallgemeine.com/article/das-bauchgefuehl-des-ostens-10029729](https://ostdeutscheallgemeine.com/article/das-bauchgefuehl-des-ostens-10029729)​  
[https://taz.de/Voelkische-Gruppe-indoktriniert-Kinder/!6186647/](https://taz.de/Voelkische-Gruppe-indoktriniert-Kinder/!6186647/)​  
[https://correctiv.org/aktuelles/afd/2026/12/08/afd-sachsen-anhalt-kabinett-siegmund-ueberblick/](https://correctiv.org/aktuelles/afd/2026/12/08/afd-sachsen-anhalt-kabinett-siegmund-ueberblick/)​  
[https://taz.de/Sachsen-Anhalt-Uebersicht-zu-allen-Personen-der-AfD--und-BSW-Fraktion/!6217643/](https://taz.de/Sachsen-Anhalt-Uebersicht-zu-allen-Personen-der-AfD--und-BSW-Fraktion/!6217643/)​  
[https://taz.de/Von-der-Berliner-Zeitung-in-die-Politik/!6237229/](https://taz.de/Von-der-Berliner-Zeitung-in-die-Politik/!6237229/)​  
[https://taz.de/AfD-Regierung-in-Sachsen-Anhalt/!6238039/](https://taz.de/AfD-Regierung-in-Sachsen-Anhalt/!6238039/)​  
[https://taz.de/Erste-AfD-Landesregierung-in-Magdeburg/!6237296/](https://taz.de/Erste-AfD-Landesregierung-in-Magdeburg/!6237296/)​  
[https://taz.de/Michael-Beleites-im-AfD-Kabinett/!6237251/](https://taz.de/Michael-Beleites-im-AfD-Kabinett/!6237251/)​  
[https://www.bundestag.de/abgeordnete/biografien/K/krah\_maximilian-1048818](https://www.bundestag.de/abgeordnete/biografien/K/krah_maximilian-1048818)​  
[https://de.wikipedia.org/wiki/G%C3%B6tz\_Kubitschek](https://de.wikipedia.org/wiki/G%C3%B6tz_Kubitschek)​  
[https://de.wikipedia.org/wiki/Martin\_Sellner](https://de.wikipedia.org/wiki/Martin_Sellner)​  
[https://de.wikipedia.org/wiki/Tobias\_Rausch\_(Politiker)](https://de.wikipedia.org/wiki/Tobias_Rausch_\(Politiker\))​  
[https://de.wikipedia.org/wiki/Bj%C3%B6rn\_H%C3%B6cke](https://de.wikipedia.org/wiki/Bj%C3%B6rn_H%C3%B6cke)​  
[https://correctiv.org/aktuelles/neue-rechte/2024/01/10/geheimplan-remigration-vertreibung-afd-rechtsextre e-november-treffen/](https://correctiv.org/aktuelles/neue-rechte/2024/01/10/geheimplan-remigration-vertreibung-afd-rechtsextreme-november-treffen/)​    
[https://de.wikipedia.org/wiki/Ulrich\_Siegmund](https://de.wikipedia.org/wiki/Ulrich_Siegmund)​

