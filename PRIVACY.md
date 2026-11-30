# Hinweise zur Datenverarbeitung

Die HTML-Anwendung berechnet Formeln und Audiodaten im Browser. Gespeicherte Formelsätze befinden sich in der lokalen IndexedDB des jeweiligen Browserkontexts. Es gibt keine integrierte Kontosynchronisierung. Beim Löschen von Website-Daten können gespeicherte Formeln verloren gehen.

Der vorhandene Anwendungscode enthält keine eigene Server-API und keine erkennbaren Fetch-, XMLHttpRequest- oder WebSocket-Aufrufe. Die optional verwendete Browser-Sprachausgabe kann abhängig von Browser, Betriebssystem und gewählter Stimme externe Dienste verwenden. Beim Öffnen externer GitHub-Links gelten die dortigen Datenschutzbedingungen. Hosting- und Browseranbieter können unabhängig vom Anwendungscode technische Daten verarbeiten.

Diese technische Beschreibung ist keine vollständige rechtliche Datenschutzerklärung für einen konkreten Hostingbetrieb.
