# GAHUD 0.19.27 | Thief II mit NewDark 1.29

Getestet mit Thief II und NewDark 1.29 in der ersten Mission der Originalkampagne und in Fanmissionen.

## Neu seit 0.19.22

- **Betrunkene Personen und Sinnesleistungen:** Ein Bierkrug kennzeichnet Personen, die im Spiel als betrunken gekennzeichnet sind. Ohr und Auge zeigen vom Durchschnitt abweichende Hör- bzw. Sehfähigkeit: Hellblau = eingeschränkt, Orange = überdurchschnittlich. Normale und unbekannte Werte erhalten kein Symbol. Betrunken bedeutet nicht automatisch eingeschränkte Sinne.
- **Friedfertigkeit:** Eine Hand zeigt die im Spiel eingestellte Kampfregel: Grün = dauerhaft friedfertig, Gelb = friedfertig bis zur Verletzung, Orange = friedfertig bis zur Bedrohung. Solche Personen können Garrett trotzdem wahrnehmen, Alarmzustände erreichen oder durch Skripte anders reagieren.

Die Zusatzsymbole lassen sich einzeln deaktivieren. Sie stehen ohne Leerplätze möglichst ausgewogen neben dem farbigen Alarmpunkt.

![Personensymbole](../graphics/ttlg/large/actors-de.png)

## Installation und Wechsel von älteren Versionen

1. Beendet Thief II und sichert Eure Spielstände, cam_mod.ini und user.bnd.
2. Falls Ihr schon eine Testversion habt, verschiebt den alten Mod-Ordner zur Sicherung aus dem Spielordner. Das gilt auch, wenn er bereits GAHUD heißt.
3. Kopiert den vollständigen Ordner GAHUD direkt neben Thief2.exe. Darin liegen dbmods, intrface, sq_scripts und strings.
4. Öffnet cam_mod.ini. Zeilen mit einem Semikolon am Anfang sind Kommentare. Fehlt eine aktive mod_path-Zeile, fügt diese Zeile hinzu:

   `mod_path GAHUD`

   Gibt es schon eine aktive Zeile, hängt +GAHUD an, zum Beispiel mod_path MyMod+GAHUD. Ersetzt einen früheren Toolbox-Eintrag durch GAHUD. Steht GAHUD bereits darin, lasst den Eintrag unverändert. Behaltet alle anderen Mods bei und speichert die Datei.
5. Richtet die sieben Tasten wie unten beschrieben ein. Startet zum Test eine neue Mission und öffnet „Toolbox - Einstellungen“. Oben links sollte GAHUD 0.19.27 stehen.

## Tastenbelegung

Die vorgeschlagenen Tastenkombinationen werden nicht automatisch eingerichtet. Eure bisherigen Belegungen bleiben erhalten. Öffnet die Steuerungsoptionen von Thief II und weist den sieben Einträgen mit dem Präfix „Toolbox“ freie Tasten zu. Bereits eingerichtete Belegungen könnt Ihr behalten.

Alternativ könnt Ihr die Tasten von Hand einrichten. Beendet Thief II und sichert die Datei user.bnd im Spielverzeichnis. Öffnet sie und die mitgelieferte Datei GAHUD_Keybindings.txt im Ordner GAHUD mit einem Texteditor.

Prüft vor dem Kopieren, welche Kombinationen in user.bnd schon belegt sind. Ist etwa e+alt+ctrl vergeben, ersetzt in der Vorlage nur das e durch einen freien Buchstaben für diese Kombination. Lasst den Befehl in Anführungszeichen unverändert. Kopiert nur die noch fehlenden Zeilen ans Ende von user.bnd und speichert die Datei.

Die folgenden Tasten sind ein Vorschlag. Die Hinweise im Spiel richten sich nach Eurer Belegung.

- `Strg + Alt + E` – Einstellungen öffnen oder schließen
- `Strg + Alt + W` – Nächster Eintrag oder im Verzeichnis nach unten blättern
- `Strg + Alt + V` – Vorheriger Eintrag oder im Verzeichnis nach oben blättern
- `Strg + Alt + A` – Eintrag auswählen oder umschalten
- `Strg + Alt + S` – Stockwerkskarte öffnen oder schließen
- `Strg + Alt + T` – Stockwerk wechseln
- `Strg + Alt + G` – Gesamtes HUD ein- oder ausblenden

Bei Problemen beendet Thief II und stellt die Sicherung von user.bnd wieder her.

Fehlt GAHUD nur in einer Mission, ist entweder ein Fehler aufgetreten, oder die Mission hat Mods unterdrückt. Wollt Ihr das ändern, dann beendet Thief II und sichert die fm.cfg im Missionsordner. Steht dort apply_dbmods 0, setzt ein Semikolon davor (;apply_dbmods 0). Speichert die Datei und startet die Mission über „Neues Spiel“. Bei Problemen stellt die gesicherte Datei wieder her.

Gewöhnliches Essen ist standardmäßig ausgeblendet. Eine eigene Zeile gahud_show_food in cam_ext.cfg blendet die bisherigen Beschriftungen wieder ein.

Zurücksetzen: Thief II schließen, die gesicherte cam_mod.ini und bei Bedarf den gesicherten Mod-Ordner und Spielstand wiederherstellen.
