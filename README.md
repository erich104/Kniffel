# 🎲 Kniffel online

Kniffel für zwei Spieler, auch zeitversetzt. Jeder erstellt sich einen Cartoon-Charakter, ein Spiel läuft über einen 5-stelligen Code.

- **Oberfläche:** eine Datei (`index.html`), gehostet auf GitHub Pages
- **Spielstand:** Firebase Realtime Database (kostenlos)
- Der Stand bleibt gespeichert, ihr könnt also jederzeit weiterspielen.

## Einrichtung

### 1. Firebase-Projekt anlegen
1. Auf [console.firebase.google.com](https://console.firebase.google.com) mit dem Google-Konto anmelden.
2. **Projekt hinzufügen**, Namen vergeben (Google Analytics kann aus bleiben).
3. Links **Build → Realtime Database → Datenbank erstellen**, Standort in Europa wählen, im **Testmodus** starten.
4. Zahnrad (Projekteinstellungen) → **Allgemein → Meine Apps → Web-App (`</>`)** hinzufügen. Dort erscheint der Block `firebaseConfig`.

### 2. Konfiguration eintragen
In `index.html` den Block `firebaseConfig` mit deinen Werten ersetzen. Prüfe, dass `databaseURL` dabei ist. Wenn sie fehlt, steht sie oben in der Realtime Database.

### 3. Regeln setzen
Realtime Database → **Regeln**, dann einfügen und veröffentlichen:

```json
{
  "rules": {
    "games": {
      "$code": { ".read": true, ".write": true }
    }
  }
}
```

Der Testmodus läuft nach 30 Tagen ab, diese Regeln nicht.

### 4. Auf GitHub Pages veröffentlichen
1. `index.html` und `README.md` in ein Repository legen und pushen.
2. Repository → **Settings → Pages** → Branch `main`, Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die Seite unter `https://DEINNAME.github.io/REPONAME/` erreichbar.

## Spielen
1. Beide öffnen den Link und erstellen ihren Charakter (Name, Frisur, Haar-, Augen- und Shirtfarbe).
2. Eine Person wählt **Neues Spiel starten** und schickt den Code samt Link der anderen.
3. Die andere gibt den Code unter **Beitreten** ein.
4. Wer dran ist, würfelt bis zu dreimal, hält Würfel durch Antippen fest und trägt das Ergebnis in ein Feld ein.
5. Der Browser merkt sich dein Spiel. Beim nächsten Öffnen geht es dort weiter.

## Regeln
- 13 Runden, 5 Würfel, pro Zug bis zu 3 Würfe.
- **Oben:** Einser bis Sechser, Summe der passenden Augen. Ab **63** Punkten gibt es **35 Bonus**.
- **Unten:** Dreierpasch und Viererpasch (Summe aller Würfel), Full House **25**, Kleine Straße **30**, Große Straße **40**, Kniffel **50**, Chance (Summe).
- Wer am Ende die meisten Punkte hat, gewinnt.
- Das Spiel kennt keine Joker-Regel. Ein Kniffel zählt nicht als Full House.

## Hinweise
- Der Firebase-`apiKey` ist kein Geheimnis. Geschützt wird die Datenbank über die Regeln.
- Wer den Spielcode kennt, kann mitlesen und schreiben. Für ein privates Spiel unter Freunden reicht das, der Code ist zufällig.
- Spielstände bleiben in der Datenbank. Alte Spiele kannst du in der Firebase-Konsole unter `games` löschen.

## Ideen für später
Revanche-Button, Anzeige des letzten Zugs, Töne, mehr als zwei Spieler, Hintergrundfarbe wählbar.
