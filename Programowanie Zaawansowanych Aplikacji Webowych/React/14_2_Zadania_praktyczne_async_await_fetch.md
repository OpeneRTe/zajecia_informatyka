# JavaScript — zadania praktyczne z `async`, `await` i `fetch`

**Klasa 4P · 45 minut · Praca indywidualna**

Napisz program, który przygotuje podpisy zdjęć, pobierze katalog galerii i wyświetli go na stronie. W trakcie ładowania użytkownik ma nadal móc korzystać z przycisku na stronie.

Możesz korzystać z [teorii o async i await](14_0_JavaScript_async_await_teoria.md) oraz [punktu 4 o Fetch API](14_React_Hooki_useEffect_Fetch_API_async_await.md).

## Przygotowanie · 5 min

W projekcie Vite z poprzedniej lekcji utwórz folder `public/praktyka`. W nim zapisz trzy pliki. Pracujesz w zwykłym JavaScript. Dotychczasowy komponent `App` pozostaw bez zmian.

**`index.html`** — wklej szkielet strony.

```html
<!doctype html>
<html lang="pl">
  <meta charset="utf-8">
  <title>Galeria klasy 4P</title>
  <h1>Galeria klasy 4P</h1>
  <button id="test">Sprawdź, czy strona działa</button>
  <button id="load">Pobierz katalog</button>
  <p id="status">Czekam na pobranie</p>
  <ul id="lista"></ul>
  <script src="./app.js"></script>
</html>
```

**`photos.json`** — wklej dane galerii. Wystarczą opisy zdjęć, pliki graficzne nie będą potrzebne.

```json
[
  { "id": 10, "alt": "Mak", "filename": "obraz1.jpg", "category": 1, "downloads": 35 },
  { "id": 11, "alt": "Lis", "filename": "obraz2.jpg", "category": 2, "downloads": 12 },
  { "id": 12, "alt": "Tulipan", "filename": "obraz3.jpg", "category": 1, "downloads": 20 }
]
```

**`app.js`** — zacznij od funkcji pomocniczej. Wywołanie `czekaj(1000)` zwraca obietnicę, która spełni się po około sekundzie.

```javascript
function czekaj(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

Uruchom `npm run dev` w katalogu projektu. Do adresu z terminala dopisz `/praktyka/index.html`, np. `http://localhost:5173/praktyka/index.html`. Otwórz konsolę przeglądarki. Wszystkie rozwiązania dopisuj w `app.js`.

## Zadanie 1. Czy strona reaguje podczas oczekiwania? · 7 min

1. Obsłuż kliknięcie przycisku `#test`. Przy każdym kliknięciu wypisz w konsoli „Kliknięto”.
2. Napisz funkcję asynchroniczną `przygotujPodpis(nazwa, ms)`. Wypisz „Start” i nazwę, poczekaj za pomocą `await` oraz `czekaj(ms)`, a następnie zwróć tekst „Gotowe” z nazwą zdjęcia.
3. Napisz funkcję asynchroniczną `pokazPodpis()`. Odbierz w niej wynik `przygotujPodpis("Mak", 3000)` za pomocą `await` i wypisz zwrócony tekst.
4. Wywołaj `pokazPodpis()` bez `await`. W kolejnej linii poza funkcją wypisz „Strona działa”.

**Sprawdź.** Odśwież stronę i w ciągu trzech sekund kliknij pierwszy przycisk. W konsoli powinny pojawić się kolejno „Start Mak”, „Strona działa”, „Kliknięto”, „Gotowe Mak”. Zmień czas na 5000 ms i sprawdź, czy możesz kliknąć kilka razy przed ostatnim komunikatem.

## Zadanie 2. Który podpis będzie gotowy pierwszy? · 10 min

Zakomentuj wywołanie `pokazPodpis()` i linię wypisującą „Strona działa”. Zachowaj definicje funkcji. W obu próbach użyj tych samych danych — **Mak 2000 ms**, **Lis 500 ms**.

1. Napisz funkcję `poKolei()`. Przygotuj podpis Maka, poczekaj na wynik i go wypisz. Dopiero wtedy rozpocznij przygotowanie podpisu Lisa i wypisz jego wynik.
2. Napisz funkcję `razem()`. Wywołaj `przygotujPodpis` najpierw dla Maka, potem dla Lisa. Zapisz obie obietnice w osobnych zmiennych **przed pierwszym** `await`. Najpierw odbierz i wypisz wynik Lisa, potem Maka.
3. W każdej funkcji rozpocznij pomiar przed pierwszym wywołaniem za pomocą `console.time("czas")`. Po wypisaniu obu wyników zakończ pomiar przez `console.timeEnd("czas")`.
4. Uruchamiaj po jednej funkcji na odświeżenie strony. W komentarzu zapisz obie kolejności komunikatów i zmierzone czasy.

**Sprawdź.** W pierwszej próbie „Start Lis” ma pojawić się po „Gotowe Mak”. W drugiej oba komunikaty „Start” powinny pojawić się od razu. Porównaj czas pierwszej próby z sumą opóźnień, a drugiej z dłuższym opóźnieniem.

**Eksperyment.** W `razem()` zamień wyłącznie kolejność odbierania i wypisywania wyników. Czy zmiana kolejności komunikatów „Gotowe” oznacza, że operacje rozpoczęły się w innej kolejności? Dopisz wniosek w komentarzu.

## Zadanie 3. Pobierz katalog zdjęć · 8 min

Zakomentuj wywołania z zadania 2. Od tej chwili pobieranie ma się rozpoczynać po kliknięciu „Pobierz katalog”.

1. Napisz funkcję asynchroniczną `pobierzZdjecia(adres)`. Wywołaj `fetch(adres)` i odbierz odpowiedź za pomocą `await`.
2. Wypisz w konsoli status HTTP. Jeżeli `ok` ma wartość `false`, zgłoś przez `throw new Error(...)` błąd z numerem statusu.
3. Odczytaj treść metodą `json()`. Użyj drugiego `await` i zwróć otrzymaną tablicę.
4. Napisz funkcję asynchroniczną `wczytajGalerie()`. Pobierz w niej dane za pomocą `pobierzZdjecia("./photos.json")` i wyświetl wynik przez `console.table()`. Podłącz funkcję do kliknięcia przycisku `#load`.

**Sprawdź.** Po odświeżeniu strony tabela powinna pojawić się dopiero po kliknięciu. Oczekiwany status to 200, a tabela ma zawierać trzy wiersze z danymi zdjęć.

## Zadanie 4. Pokaż dane na stronie · 8 min

Rozbuduj `wczytajGalerie()`. Wykorzystaj tablicę pobraną w zadaniu 3.

1. Na początku wyczyść listę `#lista` i ustaw tekst elementu `#status` na „Ładowanie galerii…”.
2. Przed pobraniem dodaj `await czekaj(2000)`, aby było widać stan ładowania. W tym czasie wypróbuj przycisk „Sprawdź, czy strona działa”.
3. Dla każdego zdjęcia utwórz element `li` za pomocą `document.createElement`. Ustaw jego `textContent` i dodaj go do listy metodą `append`.
4. Po pobraniu wyświetl liczbę zdjęć w `#status`. Dla pustej tablicy pokaż „Galeria jest pusta”. Wszystkie nazwy i liczby odczytaj z danych.

**Sprawdź.** Kliknij „Pobierz katalog” dwukrotnie, za każdym razem czekając na zakończenie pobierania. Po drugim pobraniu nadal powinny być widoczne tylko trzy pozycje.

```text
Liczba zdjęć: 3
• Mak — pobrania: 35
• Lis — pobrania: 12
• Tulipan — pobrania: 20
```

## Zadanie 5. Co zobaczy użytkownik po błędzie? · 7 min

1. W `wczytajGalerie()` obejmij oczekiwanie, pobieranie i wyświetlanie danych blokiem `try…catch`.
2. W `catch` pokaż w `#status` komunikat „Nie udało się pobrać galerii” i wypisz szczegóły błędu w konsoli.
3. Na początku pobierania zablokuj przycisk `#load` przez ustawienie `disabled` na `true`. W bloku `finally` odblokuj go. Przycisk `#test` pozostaw aktywny.
4. Wykonaj poniższe próby. Po każdej zmianie zapisz plik, odśwież stronę i kliknij „Pobierz katalog”.

| Próba | Co zmienić w `photos.json` | Oczekiwany efekt |
|---|---|---|
| Pusta galeria | Zastąp całą treść przez `[]`. | Komunikat „Galeria jest pusta”, lista bez pozycji. |
| Błędne dane | Wpisz `[{"alt":"Mak"},]` z przecinkiem przed `]`. | Status HTTP 200, błąd odczytu JSON w konsoli i komunikat o niepowodzeniu na stronie. |
| Ponowna próba | Przywróć trzy początkowe obiekty. | Galeria znów pokazuje trzy pozycje. |

**Sprawdź.** Po każdej próbie przycisk pobierania ma być ponownie aktywny. W komentarzu wskaż, przy którym `await` wystąpił błąd w drugiej próbie.

## Dla osób, które skończą wcześniej

Dodaj checkbox „Tylko kwiaty”. Po zaznaczeniu pokaż wyłącznie zdjęcia z `category === 1` i zaktualizuj licznik. Po odznaczeniu przywróć pełną listę. Użyj zapamiętanej tablicy. Sprawdź w zakładce Sieć, czy przełączanie filtra nie powoduje kolejnego żądania do `photos.json`.

## Do oddania

Oddaj folder `praktyka` z trzema plikami. W `app.js` zachowaj funkcje ze wszystkich zadań, pomiary i wnioski. Pozostaw zakomentowane wywołania prób z zadań 1 i 2 oraz działające przyciski. W `photos.json` przywróć dane początkowe.
