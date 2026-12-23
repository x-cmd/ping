# Jitter, straty i kształt rozkładu

## Dlaczego średnia nie wystarcza

Średni czas round-trip mówi ci, jakie jest typowe opóźnienie, ale nic o tym, czy łącze jest stabilne. Dwa łącza mogą mieć średnią 5 ms i dawać zupełnie różne wrażenia: jedno dostarcza każdy pakiet w 5 ms, a drugie skacze między 1 ms a 9 ms.

Liczbą, która je odróżnia, jest jitter, czyli rozrzut między najlepszym a najgorszym pakietem. W pracy interaktywnej, takiej jak shell, rozmowa głosowa, gra czy terminal przez SSH, jitter bywa gorszy niż samo opóźnienie, bo aplikacje reagują na zmiany, a nie na średnie.

## Rozrzut dla poszczególnych sond

Minimum, średnia i maksimum dla sześciu najwolniejszych lokalizacji:

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

Szerokie pasmo oznacza ścieżkę, która gubi pakiety albo je kolejkuje: pakiet, który dociera z opóźnieniem, spóźnia się nie dlatego, że wzrosła odległość, tylko dlatego, że utknął w buforze. Wąskie pasmo oznacza czystą ścieżkę.

## Rozkład

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

Kształt niesie informację, którą średnia niszczy. Jedenaście z 17 odpowiadających sond mieści się na poziomie 2 ms lub poniżej, cztery poniżej 1 ms, więc ponad połowa floty jest w granicach dwóch milisekund. Rozkład jest prawoskośny, a nie równomierny: ma gęste skupisko o niskich opóźnieniach i cienki ogon. Tylko dwie sondy przekraczają 8 ms, obie z Ameryki Północnej (Buffalo z 12.1 ms, Spokane z 8.4 ms). Ogon to dwie konkretne sieci, a nie powolny internet.

## Sonda, której nie ma na żadnym z tych wykresów

Jedna sonda miała 100% utraty pakietów. Nie jest uwzględniona w powyższych średnich i to najciekawszy punkt danych w całym pomiarze.

Cicha utrata pakietów to tryb awarii, na który średnia jest z założenia ślepa. Host, który nie działa, odrzuca połączenia i wszędzie pokazuje się jako zero. Host, który po cichu odrzuca pakiety, dla średniej wygląda dobrze: dokłada nieco zawyżoną liczbę, a w tym przypadku nie dokłada nic, bo w ogóle nie odpowiedział. Jeśli śledzisz tylko `avg`, nigdy nie zauważysz różnicy.

Dlatego Globalping zwraca `stats.loss` obok `stats.avg` i dlatego każdy poważny pomiar osiągalności traktuje utratę pakietów jako osobną serię danych, zamiast wtapiać ją w średnią.

## Sondy o najniższych opóźnieniach

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## Co operator ma z tym zrobić

Wysoka średnia przy wąskim paśmie oznacza, że ścieżka jest długa, ale czysta, a rozwiązaniem jest inna ścieżka: inny dostawca, inny PoP. Niska średnia przy szerokim paśmie oznacza, że ścieżka jest krótka, ale przeciążona, a rozwiązaniem jest zwiększenie przepustowości, a nie zmiana routingu. Sonda ze 100% utraty to w ogóle nie problem z wydajnością, tylko z osiągalnością, i powinna trafić do innej kolejki.

## Zastrzeżenia

Jeden pomiar, 2026-10-29. Przeciążenie zależy od pory dnia, a to był pojedynczy moment w ciągu doby. Podział na przedziały wynika z przyjętych przez nas granic (`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms), a nie z samych danych; przy większej liczbie sond przedziały należałoby wyznaczyć z zaobserwowanych kwantyli. Sonda ze 100% utraty to zaś pojedyncza obserwacja, która może oznaczać prawdziwą awarię, problem po stronie sondy albo filtrowanie ICMP.

> Odtworzenie: ten sam pomiar co na poprzedniej stronie; pogrupuj `results[].result.stats.avg` w przedziały, a wskaźnik utraty pakietów odczytaj z `results[].result.stats.loss`.
