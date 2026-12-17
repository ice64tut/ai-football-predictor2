# AI Football Predictor – Version 5

Öffne `index.html` in einem aktuellen Browser.

## Kader & Aufstellungen für 9 Ligen
Die neue Ansicht nutzt API-Football. Für Live-Kader und Spielaufstellungen muss ein eigener API-Schlüssel im Bereich „Kader & Aufstellungen“ eingetragen werden. Der Schlüssel wird ausschließlich im localStorage des jeweiligen Browsers gespeichert und nicht in dieser Datei.

Die App nutzt die API-Schnittstelle direkt aus dem Browser. Das kostenlose API-Football-Angebot nennt 100 Anfragen pro Tag. Die App cached Liga-/Vereinsdaten und Kader, um Anfragen zu sparen. Aufstellungen werden kürzer zwischengespeichert.

Unterstützte Ligen im Predictor: Österreichische Bundesliga, deutsche Bundesliga, englische Premier League, spanische La Liga, italienische Serie A, französische Ligue 1, deutsche 2. Bundesliga, englische Championship und niederländische Eredivisie.

Aufstellungsdaten sind nur verfügbar, wenn API-Football die jeweilige Saison/den Wettbewerb dafür abdeckt. Bestätigte Startelfs werden üblicherweise erst ca. 20–40 Minuten vor Anpfiff bereitgestellt. Keine Aufstellung wird erfunden, wenn der Anbieter keine Daten liefert.

Quelle API-Dokumentation: https://www.api-football.com/documentation-v3
