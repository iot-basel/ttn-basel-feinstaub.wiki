(optional) geht nur wenn wir LPP payload format verwenden.

1. TTN Integration für die Applikation aktivieren  
2. auf MyDevices Konto eröffnen  
3. custom-device auf MyDevices erstellen und keys eintragen  
=> dashboard füllt sich von selbst mit sensordaten.

Integration in Cayenne geht folgendermaßen (ausprobiert !):

- in TheThings-Console bei der Applikation den Knopf ‘Integration’ wählen
- Integration hinzufügen
- dann  ‘Cayenne’ auswählen
- als Process-ID einen beliebigen Namen vergeben
- Bei ‘Access Key’ den default auswählen
- und rechts unten den Knopf klicken
Das wars dann hier

In Cayenne (cayenne.mydevices.com) anmelden (ggf. neu registrieren)
- dann links Add new ‘Device/Widget’
- hier dann LoRa wählen
- dann The Things Network
- und nun - das ist der Knackpunkt !! - Cayenne LPP wählen !!
- im Fenster, das dann rechts erscheint die DEVEUI eintragen 
	- die wird am Besten kopiert aus der TheThingsNetwork-Console unter der
           Application und dem Device, da steht sie und kann einfach kopiert werden.
- dann Add Device
- und das wars.

Jetzt dauert es ein wenig, und wenn das Device auch brav zu TTN sendet, sollten die
Ergebnisse nun angezeigt werden.

ABER NUR, wenn das Device auch die Daten in dem Format sendet, welches Cayenne versteht !

Dazu muss die Software, die an TTN sendet, entsprechend angepasst werden. Leider gibt es in TTN keinen
direkten Datentyp für Feinstaub, aber mit ‘Analog Input’ kann man sich behelfen. Der Wert vom SDS011             muss
noch mit 10 multipliziert werden, da bei Cayenne der AnalogInput eine Auflösung von 100erstel erwartet.
Wenn also z.B. die SDS-Werte als PM10 und PM25 in Float vorliegen, muss der Puffer, der gesendet wird
so aussehen:
buffer[0] = 1					-> Nummer des Kanals, kann beliebig sein
buffer[1] = 2					-> Datentyp Analog IN
buffer[2] = ((int)(PM10*10))>>8. 	 -> die oberen 8 Bit des INT-Wertes
buffer[3] = ((int)(PM10*10)&0xFF	-> die unteren 8 bit

und dann das Gleiche für PM25, nur mit anderer Kanal-Nummer.
Dann kann Cayenne das richtig anzeigen.

Hört sich alles etwas kompliziert an. Aber wenn man es einmal gemacht hat, ist es ganz logisch. 😉

Es gibt auch noch eine weitere Möglichkeit, ganz ohne TTN direkt die Werte per MQTT zu Cayenne zu senden. Genaueres ist
unter https://github.com/myDevicesIoT/Cayenne-MQTT-Python zu finden. Falls gewünscht, kann ich da gerne ein Python-Script
dafür schreiben.

Danke an Reinhard Fürst für diese Anleitung