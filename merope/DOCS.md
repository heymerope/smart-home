# Merope

You need Home Assistant 2026.12.2 or newer and a Merope account.

## Connect it

1. On the "Info" tab, press "Start". When it says "Running", press "Open Web UI".
2. In Merope, open Smart home and show the code.
3. Type the code into the page and press "Connect".

Then turn on 3 switches on the "Info" tab:

- "Watchdog": Home Assistant starts the app again if it ever crashes.
- "Auto update": it stays up to date by itself.
- "Show in sidebar": you find it on the left, with a star.

## What Merope sees

Your rooms, lights, scenes, plugs, speakers, thermostats, vacuums, and door, window and motion sensors: their names and what they are doing. Of the phones on your network it keeps only the ones you pick.

## What it can switch

Lights, scenes, music and vacuums. A plug or a thermostat only after you ticked it in Merope.

It never opens a door, touches an oven or turns the heating off. The app checks this itself, here in your home, whatever our server asks for.

## Music and the welcome

- Music: pick from your speaker's favourites, the radio or the audio files in your media folder.
- Voice: what Merope says is a small file in your media folder, its name starts with "merope-voice". "Disconnect" removes it.
- Volume: after a line your speaker has the volume it had before.
- Inside: the welcome waits until your phone is in the Wi-Fi. If you picked no phone, it waits for a door or motion sensor.

## Disconnect it

Press "Disconnect" on the app's page. Merope then can't switch anything here. To delete the list of your devices in Merope too, disconnect the hub there as well.

The connection is not part of Home Assistant's backups. After you restore a backup, type in a new code.

---

# Deutsch

Du brauchst Home Assistant 2026.12.2 oder neuer und ein Konto bei Merope.

## Verbinden

1. Drücke unter "Info" auf "Starten". Sobald dort "Wird ausgeführt" steht, drücke "Benutzeroberfläche öffnen".
2. Öffne in Merope Smart Home und lass dir den Code anzeigen.
3. Gib den Code auf der Seite ein und drücke "Verbinden".

Schalte danach unter "Info" 3 Schalter ein:

- "Watchdog": Home Assistant startet die App neu, falls sie einmal abstürzt.
- "Automatische Updates": Sie bleibt von selbst aktuell.
- "In Seitenleiste anzeigen": Du findest sie links, mit einem Stern.

## Was Merope sieht

Deine Räume, Lampen, Szenen, Steckdosen, Lautsprecher, Thermostate, Staubsauger und die Sensoren für Türen, Fenster und Bewegung: ihre Namen und was sie gerade tun. Von den Handys in deinem Netz behält Merope nur die, die du auswählst.

## Was es schalten kann

Licht, Szenen, Musik und Staubsauger. Eine Steckdose oder ein Thermostat erst, wenn du es in Merope angehakt hast.

Es öffnet nie eine Tür, fasst keinen Herd an und schaltet die Heizung nicht aus. Das prüft die App selbst, hier bei dir zu Hause, egal, was unser Server verlangt.

## Musik und die Begrüßung

- Musik: Such sie dir aus den Favoriten deines Lautsprechers, dem Radio oder den Audiodateien in deinem Medienordner aus.
- Stimme: Was Merope sagt, liegt als kleine Datei in deinem Medienordner, ihr Name beginnt mit "merope-voice". "Trennen" löscht sie.
- Lautstärke: Nach dem Satz ist dein Lautsprecher wieder so laut wie vorher.
- Drinnen: Die Begrüßung wartet, bis dein Handy im WLAN ist. Hast du keins ausgewählt, wartet sie auf einen Sensor für Türen oder Bewegung.

## Trennen

Drücke auf der Seite der App "Trennen". Merope kann hier dann nichts mehr schalten. Um auch die Liste deiner Geräte bei Merope zu löschen, trenne den Hub dort zusätzlich.

Die Verbindung ist nicht Teil der Backups von Home Assistant. Wenn du ein Backup zurückspielst, gib einen neuen Code ein.
