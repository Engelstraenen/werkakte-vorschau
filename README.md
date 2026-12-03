# Werkakte Vorschau · Zahlungsabgleich

Klickbare Vorschau der Handwerker-App Werkakte mit Zahlungsabgleich & Mahnungen. Nur Beispieldaten. Es wird nichts wirklich abgerufen oder versendet.

- Aktuell (V1.2): https://engelstraenen.github.io/werkakte-vorschau/
- Vorherige Fassung (V1.1): https://engelstraenen.github.io/werkakte-vorschau/v1.1/
- Die ursprüngliche Demo bleibt unverändert: https://engelstraenen.github.io/werkakte/

In V1.2 ordnet der Abruf alle Zahlungen automatisch einer Rechnung zu. Die Übersicht zeigt jedes Paar mit Treffer (sicher/unsicher) und den Buttons OK und Ändern. Bei Ändern bleibt die Zahlung fest, die Rechnung lässt sich suchen und neu wählen. Zahlungen ohne Treffer stehen als „Keine Rechnung gefunden“ in derselben Übersicht.

Einstieg: Tab **Mehr** → **Zahlungsabgleich**.

Die echte Bankanbindung braucht später einen Vertrag mit einem Kontodienst (finAPI, GoCardless Bank Account Data oder Tink). Dafür muss sich die UG selbst verifizieren.
