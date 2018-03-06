Es gibt eine Reihe von Gründen, weshalb man einen Feinstaubsensor per [TTN](https://www.thethingsnetwork.org/)anschliessen möchte und nicht per WLAN. So kann die interessante Stelle zwar über eine Steckdose verfügen, aber vielleicht über kein (zugängliches) WLAN. 
[The Things Network](https://de.wikipedia.org/wiki/The_Things_Network) ist eine diskriminerungsfreie und für die Nutzer kostenfrei nutzbare Umsetzung des [LoRaWan Standard](https://de.wikipedia.org/wiki/Low_Power_Wide_Area_Network). Es gibt in immer Städten Enthusiasten, die solche Netze aufbauen und sich über sinnvolle Nutzungen freuen.

Das offene Netzwerk von TTN basiert auf Lorawan (Long Range Wide Area Network): ein Übertragungsprotokoll, auf das sich die Industrie geeinigt hat, um das «Internet der Dinge» voranzubringen. Mit Lora-Standard lassen sich Informationen mit sehr wenig Energie und über nicht exklusiv verteilte Funkfrequenzen weiterleiten. Jeder darf ein solches Netzwerk aufsetzen, ohne Gebühren entrichten zu müssen.

Wir arbeiten bei unserem Projekt mit [Luftdaten.info](https://luftdaten.info/) zusammen, die über 4000 Feinstaubsensoren weltweit in einem Bürger-Wissenschafts-Projekt eingebunden haben. Auf deren Website findest du auch alle Informationen (Bestellliste, Bastelanleitung), wenn du einen Feinstaubsensor per WLAN ins Internet bringen willst (Kosten etwa 40EUR). 

In unserer Anleitung für einen **LoRa-Feinstaub-Sensor** findest du:

* Einkaufsliste
* Zusammenbau der Elektronik
* TTN App registrieren auf TTN
* Firmware einspielen (Arduino IDE)
* Messstation fertigstellen
* Konfiguration der Messstation bzw. Anmelden bei feinstaub.info
* Verschiedenes
* Fragen und Anregungen

# Einkaufsliste
Wir haben hier immer auf den chinesischen Versender "AliExpress" verlinkt um die Teile zu bestellen. Es ist auch möglich diese Teile in Deutschland im Versandhandel zu bestellen, dann aber mit deutlichen höheren Preisen. AliExpress liefert zuverlässig und bis die Teile ankommen vergehen etwa sechs Wochen. Ist die einzelene Bestellung unter 22 Euro Warenwert, fält keine Zollumsatzsteuer an.

Gebraucht werden:

* ESP32 board
* Lora board
* Lora antenna
* header???
* SDS011 Feinstaub Sensor
* [DHT22, Temperatur & Luftfeuchtigkeits Sensor (optional)](https://de.aliexpress.com/wholesale?site=deu&SortType=price_asc&shipCountry=de&SearchText=dht22&CatId=523)
* BME ???
* [Käbelchen](https://de.aliexpress.com/item/Free-Shipping-80pcs-dupont-cable-jumper-wire-dupont-line-female-to-female-dupont-line-20cm-1P/701588771.html)
* [USB Flachband Stromkabel](https://de.aliexpress.com/wholesale?catId=0&initiative_id=SB_20160828005508&SearchText=micro+usb+kabel+flach), achten sie auf die Länge, den Anschluß (Mirco USB) und ob das Kabel wirklich flach ist.
* **USB Ladegerät**. Jedes Handyladegerät mit USB Anschluss und mindestens XXX mA geht. Vielleicht haben Sie noch eines rumliegen. Wenn nicht raten wir zum Einkauf in ihrem lokalen Fachhandel, es ist das einzige Gerät das mit dem Netz verbunden sein muß. 
* Kabelbinder
* **Schlauch**, möglichst nicht transparent, Innen-Durchmesser 6 mm, Länge ca. 20cm (Baumarkt)
* **Wetterschutz**, [Marley Silent HT Bogen](https://www.bauhaus.info/ht-rohre/marley-ht-bogen/p/13625028) (DN 75 87°). Kann man auch direkt im Baumarkt kaufen, bei größeren Mengen empfiehlt sich Vorbestellung.



# Messstation fertigstellen

### Aufhängen
Hängen sie die Meßstation an einer möglichst schattigen und Wettergeschützten Stelle auf. Machen Sie diese so fest, das sie ihrem Nachbarn nicht auf den Kopf fallen kann. Die offenen Enden des Rohres sollten nach unten zeigen. GGf. können sie die Enden mit Netz oder ähnlichem verschliessen, so dass keine Tiere hineinkrabbeln.
Führen sie das USB Flachkabel nach Innen. Das Kabel ist so konzipiert, dass das Fenster oder die Tür auch schliessen können.


# Verschiedenes
Dieses Projekt wurde von der [Badenova](https://www.badenova.de/web/index.jsp) im Rahmen ihres Industrienetze 4.0 Vorhabens gefördert.
**Betrieb auf eigene Verwantwortung. Es handelt sich um ein Versuch- und Bastelgerät für Experten und kein Konsumentengerät.**
Diese Dokumentation wurde von Lukas Haas und Sebastian Müller erstellt.

* in Lörrach hat ein Schüler über 10 Solar-Lora-Feinstaub-Sensoren [gebaut und aufgehängt](http://62.75.244.140:4096/data/).
* [Eine Karte mit allen Feinstaubsensoren](http://freiburg.maps.luftdaten.info/#11/47.9900/7.8200) weltweit, die in diesem Projekt mitmachen.
* [Bericht Basler Lora-Feinstaub-Sensor-Basteln](https://sbamueller.wordpress.com/2017/10/26/feinstaubsensorbasteln-in-basel/)

# Fragen und Anregungen
Wenn du Fragen oder Anregungen hast, wende dich bitte an: [Sebastian Müller](https://sbamueller.wordpress.com/feinstaub/), [sbamueller@gmail.com](mailto:sbamueller@gmail.com), [@sbamueller](https://twitter.com/sbamueller) 
