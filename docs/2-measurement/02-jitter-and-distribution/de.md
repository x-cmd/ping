# Jitter, Paketverlust und die Form der Verteilung

## Warum ein Mittelwert nicht reicht

Eine durchschnittliche Round-Trip-Time sagt Ihnen, wie hoch die typische Verzögerung ist, aber nichts darüber, ob die Verbindung stabil ist. Zwei Verbindungen können beide im Mittel bei 5 ms liegen und sich dennoch völlig unterschiedlich anfühlen: eine, die jedes Paket in 5 ms zustellt, und eine, die zwischen 1 ms und 9 ms schwankt.

Die Zahl, die beide unterscheidet, ist der Jitter, also die Spanne zwischen dem besten und dem schlechtesten Paket. Bei interaktiver Arbeit – einer Shell, einem Sprachanruf, einem Spiel, einem Terminal über SSH – ist Jitter oft schlimmer als Latenz, weil Anwendungen auf Schwankungen reagieren und nicht auf Mittelwerte.

## Die Streuung pro Probe

Minimum, Mittelwert und Maximum an den sechs langsamsten Standorten:

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

Ein breites Band bedeutet, dass ein Pfad Pakete verliert oder in Warteschlangen staut: Das Paket, das verspätet ankommt, ist nicht spät dran, weil die Strecke länger geworden wäre, sondern weil es in einem Puffer lag. Ein schmales Band bedeutet einen sauberen Pfad.

## Die Verteilung

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

Die Form enthält Informationen, die der Mittelwert vernichtet. Elf der 17 antwortenden Probes liegen bei höchstens 2 ms, vier unter 1 ms; mehr als die Hälfte der Flotte liegt also innerhalb von zwei Millisekunden. Die Verteilung ist nicht gleichmäßig gestreut, sondern rechtsschief, mit einem dichten Cluster niedriger Latenz und einem dünnen Ausläufer. Und nur zwei Probes liegen über 8 ms, beide in Nordamerika (Buffalo mit 12.1 ms, Spokane mit 8.4 ms). Der Ausläufer besteht aus zwei bestimmten Netzen, nicht aus einem langsamen Internet.

## Die Probe, die in keinem dieser Diagramme auftaucht

Eine Probe hatte 100% Paketverlust. Sie ist aus den obigen Mittelwerten ausgeschlossen, und sie ist der interessanteste Datenpunkt der gesamten Messung.

Stiller Verlust ist der Fehlerfall, für den ein Mittelwert strukturell blind ist. Ein ausgefallener Host lehnt Verbindungen ab und taucht überall als null auf. Ein Host, der Pakete stillschweigend verwirft, sieht für einen Mittelwert unauffällig aus: Er steuert eine etwas erhöhte Zahl bei oder, wie in diesem Fall, gar nichts, weil er nie geantwortet hat. Wenn Sie nur `avg` verfolgen, erfahren Sie den Unterschied nie.

Deshalb liefert Globalping `stats.loss` gleich neben `stats.avg`, und deshalb führt jede ernsthafte Erreichbarkeitsmessung den Verlust als eigene Datenreihe, statt ihn in einen Mittelwert einzurechnen.

## Die Probes mit der niedrigsten Latenz

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## Was ein Betreiber damit anfängt

Ein hoher Mittelwert bei schmalem Band bedeutet, dass der Pfad lang, aber sauber ist; Abhilfe schafft ein anderer Pfad: ein anderer Provider, ein anderer PoP. Ein niedriger Mittelwert bei breitem Band bedeutet, dass der Pfad kurz, aber überlastet ist; Abhilfe schafft mehr Kapazität, nicht anderes Routing. Eine Probe mit 100% Verlust ist überhaupt kein Performance-Problem, sondern ein Erreichbarkeitsproblem und gehört in eine andere Warteschlange.

## Einschränkungen

Eine einzige Messung, 2026-10-29. Überlastung hängt von der Tageszeit ab, und dies war ein einzelner Zeitpunkt des Tages. Die Einteilung in Bänder beruht auf von uns gewählten Grenzen (`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms) und ist nicht durch die Daten vorgegeben; bei mehr Probes sollten die Bänder aus den beobachteten Quantilen abgeleitet werden. Und die Probe mit 100% Verlust ist eine Einzelbeobachtung, hinter der ein echter Ausfall, ein Problem auf Seiten der Probe oder ICMP-Filterung stecken könnte.

> Zum Nachvollziehen: dieselbe Messung wie auf der vorherigen Seite; gruppieren Sie `results[].result.stats.avg` in Bänder und lesen Sie für die Paketverlustrate `results[].result.stats.loss` aus.
