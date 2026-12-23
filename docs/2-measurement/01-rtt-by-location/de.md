# Round-Trip-Zeit pro Probe

## Die Messung

18 Probes mit je 4 Paketen gegen `1.1.1.1`, die langsamsten zuerst.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## Warum 1.1.1.1 ein besonderer Fall ist

`1.1.1.1` ist **anycast**: Dieselbe Adresse wird von Hunderten Punkten im globalen Netz announct, und das Routing lenkt Ihren Traffic zu dem Announcement, das Ihr Netz zuerst erreicht. Den einen „Server“ gibt es nicht. Antworten wird Ihnen der Cloudflare-Standort, dem Ihr Provider zufällig am nächsten ist.

Dieses Diagramm misst also nicht die Entfernung zu einem Server. Es misst die Entfernung zum nächstgelegenen Cloudflare-Standort, gesehen durch das eigene Netz jeder Probe. Das Ziel ist konstant, die Antwort nicht.

## Das Diagramm lesen

Die Untergrenze liegt bei etwa 1 ms, und viele Orte sitzen genau dort. Tokio (Oracle), Singapur (LeaseWeb), Frankfurt, São Paulo, Kansas City, Montreal und Lagos antworten alle in rund einer Millisekunde. Praktisch heißt das: höchstens etwa hundert Kilometer von einem Cloudflare-Standort entfernt, in einem Netz, das mit ihm peert. Licht legt in Glasfaser rund 200 km pro Millisekunde zurück, eine Round-Trip-Zeit von 1 ms entspricht also einem einfachen Weg von etwa 100 km.

Buffalo (HostPapa) ist mit 12,1 ms der Ausreißer, fast zehnmal so hoch wie Tokio. Genau diese Art von Problem kann eine Messung von nur einem Standort nicht sehen: Von Frankfurt aus wirkt der Dienst tadellos, von Buffalo aus defekt, und beides stimmt im selben Augenblick.

Auch die Geografie erklärt es nicht. Falkenstein und Nürnberg (Hetzner, netcup) liegen bei 4 bis 6 ms, während Frankfurt, ein paar Hundert Kilometer entfernt, unter 1 ms bleibt. Wäre die Entfernung ausschlaggebend, lägen diese drei deutschen Städte beieinander. Das tun sie nicht, und der Abstand zwischen ihnen heißt Peering: welche Netze direkte Routen zu welchen haben und welche den Traffic über ein fremdes Backbone leiten müssen.

Das ist die praktische Lehre. Die Entfernung zwischen Nutzer und Dienst ist keine Tatsache der Geografie. Sie ist eine Tatsache der Netze, und entschieden wird sie durch Vereinbarungen, die die Nutzer nie zu sehen bekommen. Eine Latenztabelle ist eine Landkarte dieser Vereinbarungen.

## Was das für den Gemessenen bedeutet

Sind Sie in einem Netz wie dem in Buffalo, hilft alles lokale Tuning nichts. Der Pfad selbst ist lang, und beheben kann das nur, wer ihn kontrolliert. Sind Sie in einem Netz wie dem in Tokio, liegt der Dienst praktisch vor Ihrer Haustür, und jede Verschlechterung, die Sie sehen, ist lokal und nicht global. Und sind Sie in einem der Netze im Mittelfeld, lautet die interessante Frage, wer für dieses Ziel der Upstream Ihres Providers ist und ob das die kürzeste Route ist, die er hat. Das Diagramm kann diese Frage nicht beantworten, aber es bringt Sie dazu, sie zu stellen.

## Einschränkungen

Vier Pakete, ein einziger Zeitpunkt. Die Rangfolge ist stabil, die einzelnen Werte schwanken von Lauf zu Lauf um einige Zehntelmillisekunden. Und wo Probes stehen, sitzen nicht unbedingt Kunden: Eine Probe in einem Oracle-Rechenzentrum ist kein Privatkunde beim selben ISP. Außerdem wird per ICMP gemessen, das viele Netze gegenüber TCP nachrangig behandeln. Die absoluten Werte sollte man daher besser untereinander vergleichen, statt sie als die Latenz zu lesen, die Ihre Anwendung sehen wird.

> Zum Nachstellen: `POST https://api.globalping.io/v1/measurements` mit `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`, dann `GET /v1/measurements/{id}` pollen und `results[].result.stats.avg` je `results[].probe.location` auslesen.
