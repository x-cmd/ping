# Warum ein Ping nicht reicht

## Die Frage, die diese Seite beantwortet

Führen Sie `ping example.com` aus, und Sie erhalten eine Zahl. Sie wirkt wie eine Eigenschaft des Ziels, als wäre „example.com ist 30 ms entfernt“ eine Tatsache über example.com. Das ist sie nicht. Sie ist eine Tatsache über den Pfad zwischen Ihnen und dem Ziel, und zwar über genau einen von Millionen Pfaden, die es gibt.

Eine Round-Trip-Time ist eine Summe. Jeder Router, der Ihr Paket empfängt und weiterleitet, addiert seine eigene Verarbeitungszeit, jedes Glasfasersegment steuert seine Laufzeit bei, und die Antwort kommt auf demselben Weg zurück und addiert dieselben Beiträge noch einmal. Was Sie erhalten, ist eine einzige Zahl, die für eine Kette aus Dutzenden Geräten und Tausenden Kilometern steht. Eine andere Kette ergäbe eine andere Zahl.

Das ist wichtiger, als es klingt, denn der Fehler ist weit verbreitet. Ist ein Dienst langsam, will man ihn instinktiv von woanders aus prüfen. Ist aber ausgerechnet Ihr eigener Pfad der schlechte, erzählt Ihnen jede Prüfung vom selben Schreibtisch aus immer wieder dieselbe beruhigende Lüge. Die Messung ist zu Ihrem Standort hin verzerrt, und diese Verzerrung bleibt unsichtbar, bis Sie den Standort wechseln.

## Was ein Probe-Netzwerk ändert

[Globalping](https://globalping.io) ist ein von Freiwilligen getragenes Netzwerk von Mess-Probes, die in Rechenzentren und Privatanschlussnetzen auf der ganzen Welt betrieben werden. Sie geben ein Ziel an, Globalping führt die Messung von Dutzenden Messpunkten gleichzeitig aus und liefert strukturierte Ergebnisse zurück: einen Datensatz pro Probe mit Round-Trip-Times, Paketverlust und Koordinaten.

Der Gewinn besteht nicht in mehr Daten. Es ändert sich, wovon die Daten eine Stichprobe sind. Ein Ping von Ihrem Schreibtisch erfasst einen Pfad von vielen. Ein Ping von achtzehn Probes in vierzehn Ländern erfasst die Verteilung der Pfade, und eine Verteilung zeigt Ihnen Dinge, die eine einzelne Stichprobe prinzipiell nicht zeigen kann:

- Welche Standorte fern und welche nah sind, was oft mehr über Netze aussagt als über Länder
- Wie stark die Werte innerhalb eines Standorts schwanken, denn vier Probes mit 4,1, 4,2, 4,3 und 15,9 ms sind eine andere Situation als vier Probes mit 4,1, 4,2, 4,3 und 4,4 ms
- Ob jemand komplett ignoriert wird, denn eine Probe mit 100 % Paketverlust trägt zu keinem Durchschnitt etwas bei

## Die Messung hinter diesen Seiten

Alles in diesem Abschnitt stammt aus einer einzigen Messung vom **2026-10-29**: `ping 1.1.1.1`, **18 Probes auf 6 Kontinenten und in 14 Ländern**, **jeweils 4 Pakete**. Das Ziel ist bewusst eine Anycast-Adresse und damit ein gutes Untersuchungsobjekt, wie die nächste Seite erklärt.

Eine Probe (netcup, Nürnberg) hatte 100 % Paketverlust und ist aus allen angezeigten Durchschnittswerten ausgeschlossen. Sie ist ausgeschlossen, weil es sinnlos wäre, einen Knoten in den Durchschnitt einzurechnen, der nie geantwortet hat.

> CLI: `x ping` — siehe [x-cmd.com/mod/ping](https://x-cmd.com/mod/ping) Die offizielle Globalping CLI ist als `x globalping` paketiert. Daten: [api.globalping.io/v1/probes](https://api.globalping.io/v1/probes) · [api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements)

## Was das nicht ist

Zwei Einschränkungen gelten für alles Folgende, behalten Sie sie also im Hinterkopf.

Die Probes sind eine Gelegenheitsstichprobe, keine Zufallsstichprobe. Sie werden von Freiwilligen betrieben und häufen sich daher dort, wo Hosting günstig ist, vor allem in Rechenzentren. Das verschiebt das Bild zugunsten gut angebundener Netze, und ein Land ohne freiwillig betriebene Probe erscheint nicht als unerreichbar, sondern als nicht gemessen.

Vier Pakete sind eine kleine Stichprobe eines einzigen Augenblicks. Das reicht, um 1 ms von 12 ms zu unterscheiden. Es reicht nicht, um das Verhalten einer Verbindung über einen Tag zu charakterisieren. Behandeln Sie jede Zahl hier als Momentaufnahme vom 2026-10-29, und messen Sie neu, bevor Sie über irgendetwas Wichtiges einen Schluss ziehen.
