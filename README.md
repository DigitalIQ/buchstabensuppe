# Buchstabensuppe

Ein Passwortgenerator zum Umrühren. Halt die Maus gedrückt (oder den Finger auf die Suppe) und rühr zwei Runden im Kreis, dann liegt ein Passwort auf dem Löffel.

Live: https://digitaliq.github.io/buchstabensuppe/

## Was technisch passiert

- Die Zeichen kommen aus `crypto.getRandomValues`, dem kryptografischen Zufallsgenerator des Browsers.
- Die Rührbewegung (Position und Zeitstempel jedes Pointer-Events) wird mit SHA-256 gehasht und per XOR in den Zufall gemischt. Das kann den Zufall nicht schwächen.
- Rejection Sampling statt Modulo, damit jedes Zeichen gleich wahrscheinlich ist.
- Jede gewählte Zeichenklasse kommt garantiert vor. Die angezeigte Entropie rechnet das per Inklusion-Exklusion exakt heraus.
- Eine einzige HTML-Datei ohne externe Abhängigkeiten. Eine Content Security Policy verbietet jede Netzwerkverbindung.

Tastatur: Schüssel mit Tab ansteuern und die Leertaste gedrückt halten.
