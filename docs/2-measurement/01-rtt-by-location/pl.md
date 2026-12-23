# Czas round-trip w podziale na sondy

## Pomiar

18 sond, po 4 pakiety każda, cel: `1.1.1.1`, wyniki posortowane od najwolniejszych.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## Dlaczego 1.1.1.1 to szczególny przypadek

`1.1.1.1` to adres **anycast**: ten sam adres jest rozgłaszany z setek punktów globalnej sieci, a system routingu kieruje Twój ruch do tego rozgłoszenia, do którego Twoja sieć ma najbliżej. Nie ma jednego „tego serwera”. Odpowiada Ci ten punkt Cloudflare, do którego akurat Twój dostawca ma najbliżej.

Ten wykres nie mierzy więc odległości do serwera. Mierzy odległość do najbliższego punktu Cloudflare widzianą przez sieć każdej z sond. Cel jest stały, odpowiedź już nie.

## Jak czytać wykres

Dolna granica to około 1 ms i sporo lokalizacji właśnie tam się mieści. Tokio (Oracle), Singapur (LeaseWeb), Frankfurt, São Paulo, Kansas City, Montreal i Lagos odpowiadają w mniej więcej jedną milisekundę, co w praktyce oznacza, że od punktu Cloudflare dzieli je nie więcej niż około stu kilometrów, i to w sieci, która ma z nim peering. Światło w światłowodzie pokonuje mniej więcej 200 km na milisekundę, więc round-trip trwający 1 ms to około 100 km drogi w jedną stronę.

Buffalo (HostPapa) z wynikiem 12,1 ms odstaje od reszty: to prawie dziesięć razy więcej niż w Tokio. Tak właśnie wygląda problem, którego nie da się dostrzec, mierząc z jednej lokalizacji: z Frankfurtu usługa wygląda bez zarzutu, z Buffalo wygląda na zepsutą, i obie te rzeczy są prawdą w tej samej chwili.

Geografia też tego nie tłumaczy. Falkenstein i Norymberga (Hetzner, netcup) plasują się na poziomie od 4 do 6 ms, podczas gdy Frankfurt, oddalony o paręset kilometrów, schodzi poniżej 1 ms. Gdyby o liczbach decydowała odległość, te trzy niemieckie miasta trzymałyby się razem. Nie trzymają się, a dzieli je peering: które sieci mają bezpośrednie trasy do których, a które muszą przekazywać ruch przez cudzą sieć szkieletową.

I to jest praktyczna lekcja. Odległość od użytkownika do usługi nie jest faktem geograficznym. Jest faktem sieciowym, a rozstrzygają o niej umowy, których użytkownicy nigdy nie widzą. Tabela opóźnień to mapa tych umów.

## Co to oznacza dla mierzonego

Jeśli korzystasz z sieci takiej jak ta w Buffalo, żadne lokalne dostrajanie nie pomoże. Sama ścieżka jest długa, a naprawić ją może tylko ten, kto ją kontroluje. Jeśli jesteś w sieci takiej jak ta w Tokio, usługę masz właściwie pod drzwiami, a każda zauważona regresja ma charakter lokalny, nie globalny. A jeśli trafiła Ci się któraś ze średniaków, ciekawie robi się przy pytaniu, kto dla tego celu jest upstreamem Twojego dostawcy i czy to najkrótsza trasa, jaką ma do dyspozycji. Wykres na to nie odpowie, ale skłoni Cię do zadania tego pytania.

## Zastrzeżenia

Cztery pakiety, jedna chwila. Ranking jest stabilny; pojedyncze wartości zmieniają się między przebiegami o kilka dziesiątych milisekundy. Rozmieszczenie sond to też nie to samo co rozmieszczenie klientów: sonda w centrum danych Oracle to nie użytkownik domowy u tego samego ISP. Do tego pomiar wykorzystuje ICMP, któremu wiele sieci daje niższy priorytet niż TCP, więc wartości bezwzględne najlepiej porównywać między sobą, a nie traktować jako opóźnienie, które zobaczy Twoja aplikacja.

> Jak odtworzyć pomiar: wyślij `POST https://api.globalping.io/v1/measurements` z `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`, następnie odpytuj `GET /v1/measurements/{id}` i dla każdego `results[].probe.location` odczytaj `results[].result.stats.avg`.
