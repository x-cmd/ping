# Dlaczego jeden ping to za mało

## Pytanie, na które odpowiada ta strona

Uruchamiasz `ping example.com` i dostajesz liczbę. Wygląda jak cecha celu, jakby „example.com jest oddalone o 30 ms” było faktem na temat example.com. Nie jest. To fakt na temat ścieżki między tobą a celem, i to dokładnie jednej spośród milionów istniejących.

Czas podróży w obie strony (RTT) to suma. Każdy router, który odbiera twój pakiet i przekazuje go dalej, dokłada własny czas przetwarzania, każdy odcinek światłowodu dodaje swój czas propagacji, a odpowiedź wraca tą samą drogą i dolicza te same składniki jeszcze raz. Dostajesz jedną liczbę, która zastępuje cały łańcuch dziesiątek urządzeń i tysięcy kilometrów. Inny łańcuch dałby inną liczbę.

To ważniejsze, niż się wydaje, bo ten błąd jest powszechny. Gdy usługa działa wolno, odruchowo chce się ją sprawdzić z innego miejsca. Ale jeśli akurat twoja ścieżka jest tą kiepską, każdy test uruchomiony z tego samego biurka będzie ci powtarzał to samo uspokajające kłamstwo. Pomiar jest skrzywiony przez twoją lokalizację, a skrzywienia nie widać, dopóki się nie ruszysz z miejsca.

## Co zmienia sieć sond

[Globalping](https://globalping.io) to tworzona przez wolontariuszy sieć sond pomiarowych działających w centrach danych i sieciach domowych na całym świecie. Podajesz cel, sieć wykonuje pomiar jednocześnie z dziesiątek punktów obserwacyjnych i zwraca uporządkowane wyniki: po jednym rekordzie na sondę, z czasami RTT, utratą pakietów i współrzędnymi.

Zysk nie polega na tym, że danych jest więcej. Zmienia się to, czego te dane są próbką. Ping z twojego biurka to próbka jednej ścieżki spośród wielu. Ping z osiemnastu sond w czternastu krajach to próbka rozkładu ścieżek, a rozkład pokazuje rzeczy, których pojedyncza próbka z samej swojej natury pokazać nie może:

- Które lokalizacje są daleko, a które blisko, co często mówi więcej o sieciach niż o krajach
- Jak bardzo liczby różnią się w obrębie jednej lokalizacji, bo cztery sondy z wynikami 4,1, 4,2, 4,3 i 15,9 ms to inna sytuacja niż cztery sondy z wynikami 4,1, 4,2, 4,3 i 4,4 ms
- Czy ktoś nie jest całkowicie ignorowany, bo sonda ze 100% utraty pakietów nie wnosi nic do żadnej średniej

## Pomiar, na którym opierają się te strony

Wszystko w tej sekcji pochodzi z jednego pomiaru wykonanego **2026-10-29**: `ping 1.1.1.1`, **18 sond na 6 kontynentach i w 14 krajach**, **po 4 pakiety z każdej**. Celem jest celowo adres anycast, dzięki czemu dobrze nadaje się na przykład, co wyjaśnia następna strona.

Jedna sonda (netcup, Norymberga) miała 100% utraty pakietów i została wyłączona ze wszystkich pokazanych średnich. Powód: uśrednianie z udziałem węzła, który ani razu nie odpowiedział, nie miałoby sensu.

> CLI: `x ping` — zobacz [x-cmd.com/mod/ping](https://x-cmd.com/mod/ping) Oficjalne CLI Globalping jest dostępne w pakiecie jako `x globalping` Dane: [api.globalping.io/v1/probes](https://api.globalping.io/v1/probes) · [api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements)

## Czym to nie jest

Wszystkiego, co następuje dalej, dotyczą dwa zastrzeżenia, więc warto o nich pamiętać.

Sondy to próba wygodna, a nie losowa. Prowadzą je wolontariusze, więc skupiają się tam, gdzie hosting jest tani, zwłaszcza w centrach danych. Przechyla to obraz w stronę dobrze skomunikowanych sieci, a kraj bez żadnej sondy od wolontariuszy nie pojawia się jako nieosiągalny, tylko jako niezmierzony.

Cztery pakiety to mała próbka jednej chwili. Wystarczy, żeby odróżnić 1 ms od 12 ms. Nie wystarczy, żeby opisać zachowanie łącza w ciągu doby. Traktuj każdą podaną tu liczbę jako migawkę z 2026-10-29 i powtórz pomiar, zanim wyciągniesz wnioski w jakiejkolwiek istotnej sprawie.
