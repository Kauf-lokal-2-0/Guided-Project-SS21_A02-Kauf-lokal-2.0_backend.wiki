# Fachliche Domain-Erläuterung
Im folgenden Kapitel werden die einzelnen Aspekte in Form des Aufbaus des Backends näher dargestellt und erläutert.
An dieser Stelle sollte außerdem noch ein mal erwähnt werden, dass es sich hierbei nur um die Erläuterung der fachlichen
Seite handelt. Technische Aspekte werden in diesem Kapitel nicht aufgegriffen.
## Das Model
Im Rahmen des Projektes sollte eine Applikation entwickelt werden, welche die aktuelle Lage der lokalen Händler, bedingt durch
die COVID-19-Pandemie, verbessert. Hierbei kann ein Händler verschiedene Angebote erstellen, Coupons an Nutzer ausgeben, Umfragen erstellen
und allgemein durch Gamification die Kundenbindung stärken. Dieses Unterkapitel listet hierfür das von uns entwickelte Model auf und erläutert dieses 
im Einzelnen. Die einzelnen Funktionen der Entities werden später erläutert.
### Vendor
Der Vendor ist der "Kern" des Models. Mit dieser Entity ist ein einzelner Händler gemeint, welcher die App für seinen lokalen
Laden verwenden kann. Der Vendor besitzt die meisten Beziehungen zu den anderen Entities und spielt in der Gesamtapplikation die
größte Rolle. Die Vendors werden durch die verschiedenen Angebote in der Nähe des Users definiert. Ein Vendor kann für seinen
Laden ein Angebot erstellen, welches der User einsehen kann. Dieses Angebot besteht aus verschiedenen Informationen wie beispielsweise
einer Internetadresse, einem Titel, einer Adresse, den Öffnungszeiten etc. Zusätzlich existiert hier eine entsprechende Route sowie eine
Möglichkeit, zu verschiedenen Coupons zu gelangen. Durch entsprechende Logos und Bilder kann ein Laden schneller identifiziert werden. 
Die Angebote können vom User bewertet werden (siehe Rating).
### OpeningTime
Ein vom Vendor erstelltes Angebot wird durch eine entsprechende OpeningTime ergänzt. Hierbei kann vom Vendor ein entsprechender
Zeitpunkt ausgewählt werden, in welchem ein Laden geöffnet ist.
### User
Der User auf der anderen Seite, ist später eine natürliche Person, welche die App im Alltag bedient und die verschiedenen Angebote der Vendors
konsumiert und nutzt. Im Fokus steht hier der Teil der Gamification, der User soll hierbei ein spielerisches Erlebnis mit der
App entwickeln und hierdurch einen größeren Bezug zur App herstellen.
### Address
Bezüglich der beiden Entities Vendor und User muss ein Entity existieren, welches die jeweilige Adresse darstellt. So kann 
beispielsweise für den Vendor und den User eine jeweils unterschiedliche individuelle Adresse angelegt werden.
### Rating
Der User hat die Möglichkeit, ein Angebot eines Vendors zu bewerten. Ein entsprechender Durchschnitt der von den Usern 
abgegebenen Bewertungen wird im Hintergrund ausgerechnet und im Frontend für das jeweilige Angebot angezeigt.
### Event
Neben den Angeboten existiert in der App zusätzlich noch ein Newsfeed, welcher verschiedene Informationen der jeweiligen 
Vendors enthält. Hier werden beispielsweise verschiedene Nachrichten, Coupons sowie Umfragen angezeigt (im Folgenden näher
erläutert). Allgemein werden diese Möglichkeiten als Events bezeichnet, letztendlich beschreiben diese Events unterschiedliche
Typen von Kommunikationen mit dem User.
### Message
Ein Vendor hat die Möglichkeit, mit den Usern über eine Message zu kommunizieren. Diese wird im Newsfeed aufgelistet und kann 
vom User eingesehen werden.
### Poll
Ein Vendor hat die Möglichkeit, den Usern eine Umfrage anzubieten. Diese kann vom User eingesehen und beantwortet werden. Hierbei können
mehrere Antworten zur Auswahl stehen, welche vom User ausgewählt werden können.
### PollOption
Eine PollOption ist eine entsprechende Antwort, welche vom Vendor für diese Poll erstellt wurde und vom User ausgewählt werden
kann.
### Coupon
Der Vendor hat die Möglichkeit, einen Coupon für die User zu erstellen, welcher dann in dem jeweiligen Laden eingelöst
werden kann. Der User kann im Newsfeed einsehen, dass ein neuer Coupon vom Vendor veröffentlicht wurde. Sobald der User
auf diese Nachricht drückt, wird er zum entsprechenden Coupon weitergeleitet.
### Experience
Jeder User hat die Möglichkeit gewisse Erfahrungspunkte (Gamification) mit Bezug zu den verschiedenen Vendors zu sammeln. Das 
Sammeln der Erfahrungspunkte kann beispielsweise durch eine Aktion geschehen, welche der Vendor vorgegeben hat. Nach Abschluss 
der Aktion werden die entsprechenden Erfahrungspunkte dem Profil des Users gutgeschrieben.
## Zusatz: Enums und DTOs
Die folgenden Unterkapitel erläutern zusätzliche Klassen, welche für einige der vorher genannten Entities benötigt werden.
### Enum: EventTypes
Beinhaltet die verschiedenen Typen eines Events, hier wird definiert, ob ein Event eine Message, eine Poll oder einen Coupon darstellt.
Zudem kann hier der Typ des "Updates" definiert werden, welcher eine Aktualisierung eines Vendors im Ganzen darstellt (beispielsweise 
eine Aktualisierung der Öffnungszeiten).
### Enum: VendorCategory
Beschreibt die Kategorie eines Vendors (beispielsweise ob ein Vendor ein Geschäft (unterschiedliche Arten) oder ein Restaurant ist).
### DTOs
Für die Kommunikation zwischen Backend und Frontend wurden verschiedene DTOs angelegt, welche identisch mit dem eigentlichen
Model, also den Entities sind.
