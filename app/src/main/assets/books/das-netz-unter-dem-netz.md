# Das Netz unter dem Netz
## Eine Geschichte über Jonas Wendt

# Kapitel 1 – Stille

Um 6:12 Uhr an einem Dienstag im März hörte das Internet auf zu existieren.

Jedenfalls fühlte es sich so an. Jonas Wendt saß in seiner Küche in Leipzig, eine Tasse Kaffee in der einen Hand, das Handy in der anderen, und starrte auf den kleinen drehenden Kreis, der nicht aufhören wollte zu drehen. Keine Nachrichten. Kein Wetter. Keine Mails. Das WLAN-Symbol war voll, das Mobilfunknetz zeigte vier Balken, und trotzdem kam nichts durch.

Zuerst dachte er an seinen Router. Er zog den Stecker, zählte bis dreißig, steckte ihn wieder ein. Die Lämpchen blinkten grün. Nichts.

Dann klopfte es an der Tür. Frau Albrecht von gegenüber, achtzig Jahre alt, im Bademantel, das Tablet unter dem Arm.

„Jonas, Sie machen doch was mit Computern. Mein Enkel ruft immer um sechs an, aus Kanada. Heute nicht. Ist das Ding kaputt?“

„Ich glaube nicht, dass es Ihr Tablet ist“, sagte Jonas langsam.

Im Treppenhaus wurden Türen geöffnet. Stimmen. Jemand fragte, ob bei den anderen auch nichts ginge. Jemand anderes sagte, dass sein Bankterminal im Laden keine Karten mehr annahm. Ein Kind weinte, weil das Tablet die Lieblingsserie nicht mehr abspielte.

Jonas ging zurück in die Wohnung und klappte seinen Laptop auf. Er war 34 Jahre alt und Netzwerk-Programmierer. Sein Job war es, dafür zu sorgen, dass Daten von A nach B kamen, schnell und zuverlässig. Er wusste, was er tun musste: herausfinden, *wo* die Daten stecken blieben.

Er tippte einen Befehl, den er schon tausendmal benutzt hatte: `traceroute`. Das Programm schickt kleine Testpakete los und zeigt jede Station, über die sie reisen – wie Stempel in einem Reisepass.

Die erste Station antwortete: sein Router. Die zweite: der Knoten seines Anbieters in Leipzig. Die dritte: ein großer Verteiler in Frankfurt.

Und dann: Sternchen. Nur noch Sternchen.

```
4  * * *
5  * * *
6  * * *
```

Frankfurt. Dort steht einer der größten Internet-Knotenpunkte der Welt, ein Ort, an dem hunderte Netzwerke ihre Daten austauschen. Wenn dort etwas schiefging, merkte man das in ganz Europa.

Jonas lehnte sich zurück. Sein Kaffee war kalt geworden.

„Das Internet hat doch gar kein Zentrum“, murmelte er. „Genau dafür wurde es erfunden.“

Und das stimmte. Er kannte die Geschichte auswendig.

# Kapitel 2 – Ein Netz, das nicht stirbt

Anfang der 1960er-Jahre saß ein Ingenieur namens Paul Baran in einem Büro der RAND Corporation in Kalifornien und dachte über eine furchtbare Frage nach: Wie kann ein Kommunikationsnetz einen Atomkrieg überleben?

Die Telefonnetze dieser Zeit waren wie ein Stern gebaut. In der Mitte stand eine große Vermittlungszentrale, und alle Leitungen liefen dort zusammen. Wer die Mitte zerstörte, zerstörte alles.

Barans Idee war radikal: ein Netz ohne Mitte. Jeder Knoten ist mit mehreren Nachbarn verbunden, wie die Maschen eines Fischernetzes. Fällt ein Knoten aus, suchen sich die Nachrichten einfach einen anderen Weg.

Ungefähr zur selben Zeit hatte in England ein Forscher namens Donald Davies eine ganz ähnliche Idee, ohne von Baran zu wissen. Davies gab dem Ganzen auch einen Namen: Er zerlegte Nachrichten in kleine Stücke und nannte sie *Pakete*. Jedes Paket trägt die Zieladresse auf dem Rücken und reist für sich allein durch das Netz. Am Ziel werden die Pakete wieder zusammengesetzt, wie ein Puzzle.

„Packet Switching“ – Paketvermittlung. Darauf beruht bis heute jede Nachricht, jedes Video, jede Website.

Am 29. Oktober 1969 wurde es ernst. Ein Student namens Charley Kline saß an der Universität von Kalifornien in Los Angeles und wollte sich über das neue ARPANET bei einem Computer am Stanford Research Institute einloggen, mehr als 500 Kilometer entfernt. Er tippte ein L. Dann ein O. Dann stürzte das System ab.

Die erste Nachricht in der Geschichte des Internets lautete also: „LO“.

Jonas fand das immer großartig. Als hätte das Netz selbst „Lo and behold“ sagen wollen – „Seht her!“

Ein paar Jahre später, 1974, veröffentlichten Vint Cerf und Bob Kahn die Grundlage dafür, dass viele verschiedene Netze miteinander sprechen konnten: ein gemeinsames Regelwerk, aus dem TCP/IP wurde. Ein Netz aus Netzen. Ein *Inter-Net*.

Und 1989 schrieb Tim Berners-Lee am Forschungszentrum CERN bei Genf einen Vorschlag, wie Forscher ihre Dokumente miteinander verlinken könnten. Sein Chef schrieb angeblich an den Rand: „Vage, aber spannend.“ Daraus wurde das World Wide Web.

Jonas klappte den Laptop zu. Die Theorie war schön. Aber die Praxis sah anders aus. Über die Jahrzehnte hatten sich die Daten an wenigen riesigen Knoten gesammelt, bei wenigen riesigen Firmen, in wenigen riesigen Rechenzentren. Das Fischernetz war wieder zu einem Stern geworden.

Und heute Morgen war die Mitte des Sterns ausgefallen.

# Kapitel 3 – Die Kiste im Keller

Gegen Mittag war klar, dass es nicht schnell vorbeigehen würde. Im Radio – dem alten, batteriebetriebenen Radio, das Jonas' Vater ihm einmal geschenkt hatte – sprach ein Sprecher von einem „schwerwiegenden Fehler in der Routing-Infrastruktur“. Mehrere große Knotenpunkte hätten sich gegenseitig falsche Wegbeschreibungen geschickt. Die Pakete irrten im Kreis. Techniker arbeiteten daran. Man rechne mit mehreren Tagen.

Mehrere Tage.

Jonas dachte an Frau Albrecht und ihren Enkel. An den Laden unten, der kein Geld annehmen konnte. An die Arztpraxis an der Ecke, deren Termine alle in einer Cloud lagen.

Dann dachte er an die Kiste im Keller.

Er nahm die Taschenlampe und stieg hinunter. Zwischen Fahrradreifen und Umzugskartons stand eine graue Plastikbox mit der Aufschrift „BASTELKRAM – NICHT WEGWERFEN“. Darin: zwanzig kleine Platinen, nicht größer als eine Streichholzschachtel. Jede hatte einen ESP32-Chip, einen kleinen Bildschirm und eine Antenne.

Er hatte sie vor zwei Jahren gekauft, für ein Wochenendprojekt, das er nie fertig gemacht hatte. Es waren LoRa-Funkmodule. LoRa steht für „Long Range“ – große Reichweite. Diese Funkchips können winzige Datenmengen über mehrere Kilometer schicken, und sie brauchen dafür so wenig Strom, dass eine kleine Batterie tagelang reicht. Sie brauchen kein Internet, keinen Mobilfunkmast, keine Firma. Nur Luft zwischen zwei Antennen.

Das Besondere war nicht die Reichweite. Das Besondere war, was man daraus bauen konnte: ein Mesh-Netz. Jedes Gerät empfängt Nachrichten und gibt sie an die Nachbarn weiter. Gerät A erreicht Gerät B, B erreicht C, und so springt eine Nachricht von Dach zu Dach durch die ganze Stadt.

Ein Fischernetz. Genau wie Paul Baran es sich vorgestellt hatte.

Jonas hielt eine der Platinen ins Licht der Taschenlampe und grinste zum ersten Mal an diesem Tag.

„Okay“, sagte er zu niemandem. „Dann bauen wir halt ein neues Internet.“

# Kapitel 4 – Faden

Er programmierte die ganze Nacht.

Es gab bereits Open-Source-Software für solche Funknetze, und Jonas benutzte sie als Grundlage. Aber er brauchte etwas Einfacheres. Etwas, das auch Frau Albrecht bedienen konnte. Etwas, das man an einen Supermarkt, eine Apotheke und eine Arztpraxis verteilen konnte, ohne eine Anleitung zu schreiben.

Er nannte es „Faden“.

Die Idee war simpel: Jeder Knoten hatte einen Namen, den man auf dem kleinen Bildschirm sah. Man verband ihn per Bluetooth mit dem Handy und konnte dann kurze Textnachrichten schicken – nicht an eine Adresse im Internet, sondern an einen anderen Knoten in der Nähe. Oder an alle.

Das schwierigste Problem war das, was Netzwerker „Flooding“ nennen. Wenn jeder Knoten jede Nachricht an alle Nachbarn weitergibt, dann geben die Nachbarn sie wieder zurück, und die wieder zurück, und nach ein paar Sekunden ist die Luft voller Kopien derselben Nachricht. Wie ein Gerücht, das sich so oft wiederholt, bis niemand mehr etwas anderes hört.

Jonas löste das mit zwei Tricks. Erstens bekam jede Nachricht eine eindeutige Nummer. Wer eine Nummer schon gesehen hatte, gab sie nicht noch einmal weiter. Zweitens bekam jede Nachricht einen Zähler, ein sogenanntes „Hop Limit“. Bei jedem Sprung von Knoten zu Knoten wurde er um eins kleiner. Bei null starb die Nachricht. Die gleiche Idee steckt übrigens in jedem Internet-Paket: ein Feld namens TTL, „Time to Live“, Lebenszeit.

Um vier Uhr morgens flashte er die Software auf die ersten zwei Platinen. Er legte eine auf seinen Küchentisch und trug die andere hinunter in den Hof.

Auf seinem Handy tippte er: *Test 1. Hört mich jemand?*

Auf dem winzigen Bildschirm im Hof erschien, nach einer Sekunde, die schönste Nachricht, die er je gesehen hatte:

**Test 1. Hört mich jemand?**

# Kapitel 5 – Dächer

Am nächsten Morgen klingelte Jonas bei allen Nachbarn.

Es war erstaunlich, wie schnell Menschen mitmachen, wenn sie etwas wirklich brauchen. Herr Demir aus dem dritten Stock hatte einen Schlüssel zum Dach. Die Studentin Mia aus dem Erdgeschoss kannte jemanden im Hochhaus zwei Straßen weiter. Der Besitzer des Kiosks an der Ecke stellte einen Knoten in sein Schaufenster und klebte einen Zettel daran: *Nachrichten hier abgeben – kostenlos*.

Höhe war alles. Funkwellen dieser Art lieben freie Sicht. Ein Knoten im Keller kam kaum durch die nächste Wand. Ein Knoten auf einem Dach reichte manchmal drei, vier Kilometer weit.

Bis zum Nachmittag hingen neunzehn Knoten über das Viertel verteilt: auf Dächern, an Balkonen, in Schaufenstern, einer sogar am Kirchturm, mit Erlaubnis der Pfarrerin, die selbst die Leiter festhielt.

Und dann begannen die Nachrichten zu fließen.

*Apotheke Karl-Heine-Straße hat noch Insulin. Bitte nur bei Bedarf kommen.*

*Wer hat einen Generator? Brauchen Strom für Kühlschrank in der Kita.*

*Bäckerei Kraus nimmt Bargeld und schreibt an.*

*Suche Herrn Peters, 78, Hausnummer 14, geht nicht an die Tür.* – Und zwanzig Minuten später: *Herr Peters ist okay, war bei seiner Tochter.*

Jonas saß am Küchentisch und sah den Nachrichten zu, wie andere Leute einem Aquarium zusehen. Jede Zeile war ein kleiner Beweis, dass es funktionierte. Kein Server. Keine Firma. Keine Mitte. Nur neunzehn Streichholzschachteln und ein Haufen Leute, die einander helfen wollten.

Dann kam eine Nachricht, die nicht aus dem Viertel stammte.

*Hier ist Knoten HALLE-01. Wir haben eure Nachrichten empfangen. Wer seid ihr?*

Halle lag mehr als dreißig Kilometer entfernt.

# Kapitel 6 – Das Netz wächst

Es stellte sich heraus, dass Jonas nicht der Einzige mit einer Kiste im Keller war.

In Halle gab es eine Gruppe von Funkamateuren, die seit Jahren mit genau solchen Geräten experimentierten. Sie hatten einen Knoten auf einem Fernmeldeturm, und an einem guten Tag hörte der Knoten bis nach Leipzig. Als sie Jonas' Nachrichten sahen, merkten sie sofort, was da passierte.

Innerhalb von zwei Tagen schlossen sich Gruppen aus Dresden, Chemnitz und Erfurt an. Jonas stellte den Code von „Faden“ online – nein, Moment, das Internet ging ja nicht. Er stellte ihn auf USB-Sticks, die mit dem Fahrrad, dem Auto und einmal sogar mit einem Regionalzug weitergegeben wurden. Die Leute nannten es „Turnschuh-Netzwerk“, und Jonas musste lachen, weil das tatsächlich ein echter Begriff aus der Informatik war: Wenn Daten zu Fuß transportiert werden, spricht man scherzhaft von „Sneakernet“.

Natürlich war das Funknetz kein Ersatz für das Internet. Man konnte keine Videos schicken, keine Fotos, keine großen Dateien. Ein LoRa-Netz überträgt manchmal nur ein paar hundert Bits pro Sekunde – ein normaler Internetanschluss schafft hunderttausendmal mehr. Aber für eine kurze Nachricht reichte es. Und eine kurze Nachricht war oft alles, was jemand brauchte.

*Bin okay.*
*Brauche Hilfe.*
*Wo bist du?*
*Ich komme.*

Am vierten Tag kam eine Nachricht über drei Städte und siebzehn Sprünge bei Jonas an. Sie war an Frau Albrecht gerichtet.

Ein Funkamateur in Hamburg hatte eine Kurzwellenverbindung nach Kanada. Auf diesem Weg, über Funk, über den Atlantik, über das Fischernetz aus Streichholzschachteln, hatte ihr Enkel sie gefunden.

*Oma, mir geht's gut. Ich vermisse dich. Ich rufe an, sobald es wieder geht.*

Jonas druckte die Nachricht nicht aus, denn sein Drucker brauchte WLAN. Er schrieb sie mit der Hand ab und brachte sie hinüber.

Frau Albrecht las sie dreimal. Dann umarmte sie ihn, mitten im Treppenhaus, im Bademantel.

# Kapitel 7 – Danach

Am sechsten Tag war das Internet wieder da.

Es passierte ganz plötzlich. Um 14:03 Uhr vibrierten alle Handys im Haus gleichzeitig, weil sechs Tage voller Nachrichten auf einmal ankamen. Im Treppenhaus jubelte jemand. Frau Albrecht telefonierte zwei Stunden mit Kanada.

Die Knoten blieben trotzdem hängen. Niemand nahm sie ab. Der Kiosk ließ seinen Zettel im Fenster. Die Pfarrerin sagte, der Kirchturm habe noch nie so etwas Nützliches getragen.

Ein paar Wochen später bekam Jonas eine Einladung zu einer Konferenz in Berlin. Er sollte erzählen, was passiert war. Er stand vor vierhundert Leuten, in einem Raum voller Netzwerkingenieure, und war nervöser als in der ganzen Woche ohne Internet.

„Wir haben in den letzten fünfzig Jahren etwas vergessen“, sagte er. „Das Internet wurde als Netz ohne Mitte erfunden. Paul Baran wollte ein Netz, das nicht stirbt, wenn ein einzelner Punkt ausfällt. Und dann haben wir, Stück für Stück, wieder eine Mitte gebaut. Weil es bequemer war. Weil es billiger war. Weil es schneller war.“

Er hielt eine kleine Platine hoch.

„Das hier kostet weniger als eine Pizza. Es läuft mit einem Akku tagelang. Es braucht keine Firma und kein Abo. Ich sage nicht, dass wir das Internet abschaffen sollen. Ich sage: Wir brauchen ein Netz unter dem Netz. Einen Notfallfaden. Für den Tag, an dem die Mitte wieder ausfällt.“

Es war still im Saal. Dann klatschte jemand. Dann alle.

Später, auf dem Rückweg im Zug, schrieb ihm eine Schülerin aus Bayern, die den Vortrag im Stream gesehen hatte. Sie hatte drei der Platinen zu Weihnachten bekommen und wollte wissen, wie man anfängt.

Jonas lächelte und tippte die Antwort, die er sich selbst zwei Jahre zu spät gegeben hatte:

*Hol die Kiste aus dem Keller. Und bau einfach los.*

**ENDE**

---

*Was an dieser Geschichte echt ist: Paul Baran und Donald Davies haben die Paketvermittlung unabhängig voneinander erfunden. Die erste ARPANET-Nachricht vom 29. Oktober 1969 lautete wirklich „LO“, weil das System abstürzte. Vint Cerf und Bob Kahn legten 1974 die Grundlage für TCP/IP, und Tim Berners-Lee schlug 1989 am CERN das World Wide Web vor. LoRa-Funk, ESP32-Chips, Mesh-Netze, Hop Limits, TTL und „Sneakernet“ gibt es alle wirklich. Jonas, Leipzig ohne Internet und „Faden“ sind erfunden – noch.*
