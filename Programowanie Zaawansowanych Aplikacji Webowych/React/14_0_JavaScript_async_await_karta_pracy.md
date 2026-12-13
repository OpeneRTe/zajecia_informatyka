Karta pracy
 Jak działają async i await w JavaScript?


Część 1. Test pojęć i teorii (5 punktów)

Zadanie 1.1. Prawda czy Fałsz? (3 punkty)

Oceń prawdziwość poniższych zdań. Wpisz znak X w odpowiedniej kolumnie tabeli.

Treść zdania	Prawda	Fałsz
- Dopisanie słowa async przed definicją funkcji powoduje, że jej wywołanie zawsze zwraca obietnicę (Promise).		Prawda/Fałsz
- Słowo kluczowe await można użyć w dowolnym miejscu w kodzie, również poza funkcją oznaczoną jako async.	Prawda/Fałsz
- Instrukcja await blokuje cały wątek przeglądarki i wstrzymuje wykonywanie kodu synchronicznego znajdującego się poza funkcją. Prawda/Fałsz		

Zadanie 1.2. Stany Obietnicy (Promise) (2 punkty)

Dopasuj opisy zdarzeń z galerii zdjęć do odpowiadających im nazw stanów obietnicy (pending, fulfilled, rejected).

Opis zdarzenia z galerii	Nazwa stanu obietnicy
- Przeglądarka wysłała żądanie do serwera i czeka na odpowiedź.	.........
- Podczas pobierania danych nastąpiła przerwa w połączeniu i wystąpił błąd. .........	
- Operacja zakończyła się sukcesem i funkcja udostępniła gotową tablicę ze zdjęciami. ..............	

Część 2. Analiza kodu i mechanizm await (4 punkty)

Zadanie 2.1. Zwykła funkcja vs funkcja async (2 punkty)

Przeanalizuj poniższe deklaracje funkcji:

```js
function readTitle() {
  return "Mak";
}

async function readTitleAsync() {
  return "Mak";
}

const title = readTitle();
const titlePromise = readTitleAsync();
```

1. Jaką wartość otrzymuje zmienna title po wykonaniu pierwszej funkcji?
Odpowiedź: ................................................................................................................................................
1. Jaka jest różnica między zawartością zmiennej titlePromise a zmienną title?
Odpowiedź: ................................................................................................................................................

Zadanie 2.2. Chronologia etapów instrukcji await (2 punkty)

Wpisz w nawiasach cyfry od 1 do 4, ustalając poprawną kolejność chronologiczną zdarzeń zachodzących przy wykonywaniu linii const name = await getPhotoName();:

* ( ... ) Zawieś bieżącą funkcję: JavaScript zapamiętuje miejsce zawieszenia w await. Kod wywołujący funkcję wykonuje się dalej.
* ( ... ) Wywołaj funkcję: JavaScript wykonuje getPhotoName() i otrzymuje obiekt obietnicy.
* ( ... ) Wznów funkcję z wynikiem: Po spełnieniu obietnicy i zakończeniu aktualnego kodu synchronicznego funkcja wznawia pracę, a wynik trafia do name.
* ( ... ) Przejdź do obsługi wyjątku: W przypadku odrzucenia obietnicy w miejscu await generowany jest błąd przechodzący do bloku catch.

Część 3. Śledzenie kolejności komunikatów w konsoli (4 punkty)

Zadanie 3.1. Przewidywanie wyniku w konsoli (2 punkty)

Przeanalizuj poniższy program:

```javascript
async function getPhotoName() {
  return "Mak";
}

async function showPhotoName() {
  console.log("1. Odczytuję nazwę zdjęcia");
  const name = await getPhotoName();
  console.log("3. Nazwa zdjęcia:", name);
}

showPhotoName();
console.log("2. Kod poza funkcją działa dalej");
```

Podaj w kolejności komunikaty, które zostaną wypisane w konsoli przeglądarki:

* Komunikat 1: ....................................................................................................................
* Komunikat 2: ....................................................................................................................
* Komunikat 3: ....................................................................................................................

Zadanie 3.2. Pytanie analityczne (2 punkty)

Mimo że wartość w getPhotoName() jest gotowa od razu (return "Mak"), komunikat oznaczony cyfrą 2 pojawia się przed komunikatem z cyfrą 3. Wyjaśnij, z czego wynika ta kolejność.

Wyjaśnienie: ................................................................................................................................................................................
................................................................................................................................................................................

Część 4. Obsługa błędów i sytuacje wyjątkowe (4 punkty)

Zadanie 4.1. Praca z blokiem try...catch (2 punkty)

Przeanalizuj funkcje obsługujące brak opisu zdjęcia:

```javascript

async function readCaption(photo) {
  if (!photo.alt) throw new Error("Brak podpisu zdjęcia");
  return photo.alt;
}

async function displayCaption(photo) {
  try {
    const caption = await readCaption(photo);
    console.log("Podpis:", caption);
  } catch (error) {
    console.log(error.message);
  }
}

displayCaption({ alt: "" });

```
1. Co zostanie wyświetlone w konsoli po wywołaniu displayCaption({ alt: "" })?
Odpowiedź: ....................................................................................................................
2. Jaki komunikat pojawi się w konsoli po wywołaniu displayCaption({ alt: "Mak" })?
Odpowiedź: ....................................................................................................................

Zadanie 4.2. Przepływ sterowania w przypadku błędu (2 punkty)

1. Którą instrukcję z bloku try pominie interpreter JavaScript po zgłoszeniu błędu przez readCaption({ alt: "" })?
Odpowiedź: ....................................................................................................................
2. W którym miejscu kod rozpocznie ponowne wykonywanie instrukcji?
Odpowiedź: ....................................................................................................................

Część 5. Podsumowanie syntezy (3 punkty)

Uzupełnij wolne miejsca w poniższej notatce podsumowującej:

Dopisanie słowa kluczowego (1) .............................. sprawia, że funkcja zawsze zwraca obiekt obietnicy. Użycie (2) .............................. przed obietnicą wstrzymuje wykonywanie wnętrza tej funkcji do momentu jej spełnienia lub odrzucenia. W tym czasie kod synchroniczny znajdujący się poza funkcją działa (3) .............................. . Do wyłapywania błędów z odrzuconych obietnic służy blok (4) .............................. .

Klucz odpowiedzi i punktacja dla nauczyciela

Część 1. Test pojęć i teorii (5 pkt)

* Zadanie 1.1 (3 pkt — po 1 pkt za każdy wiersz):
  1. Dopisanie async przed funkcją -> Prawda
  2. Słowo await w dowolnym miejscu -> Fałsz (wymaga funkcji async)
  3. await blokuje cały wątek przeglądarki -> Fałsz (zawiesza tylko daną funkcję async)
* Zadanie 1.2 (2 pkt):
  * Przeglądarka wysłała żądanie i czeka -> pending
  * Nastąpiła przerwa w połączeniu i błąd -> rejected
  * Operacja zakończyła się sukcesem -> fulfilled

Część 2. Analiza kodu i mechanizm await (4 pkt)

* Zadanie 2.1 (2 pkt — po 1 pkt za odpowiedź):
  1. title zawiera bezpośrednio tekst "Mak".
  2. titlePromise zawiera obiekt obietnicy (Promise), której spełnioną wartością jest "Mak".
* Zadanie 2.2 (2 pkt):
  * Poprawna kolejność chronologiczna: ( 2 ) Zawieś bieżącą funkcję, ( 1 ) Wywołaj funkcję, ( 3 ) Wznów funkcję z wynikiem, ( 4 ) Przejdź do obsługi wyjątku.

Część 3. Śledzenie kolejności komunikatów w konsoli (4 pkt)

* Zadanie 3.1 (2 pkt):
  * Komunikat 1: 1. Odczytuję nazwę zdjęcia
  * Komunikat 2: 2. Kod poza funkcją działa dalej
  * Komunikat 3: 3. Nazwa zdjęcia: Mak
* Zadanie 3.2 (2 pkt):
  * Użycie await powoduje natychmiastowe zawieszenie funkcji showPhotoName() i przekazanie sterowania do głównego wątku. Przeglądarka wykonuje najpierw kod synchroniczny (console.log("2...")), a Dopiero potem wznawia zawieszoną funkcję asynchroniczną.

Część 4. Obsługa błędów i sytuacje wyjątkowe (4 pkt)

* Zadanie 4.1 (2 pkt — po 1 pkt za odpowiedź):
  1. "Brak podpisu zdjęcia"
  2. "Podpis: Mak"
* Zadanie 4.2 (2 pkt — po 1 pkt za odpowiedź):
  1. Pominie instrukcję console.log("Podpis:", caption);.
  2. Wznowi wykonanie w bloku catch od linii console.log(error.message);.

Część 5. Podsumowanie syntezy (3 pkt)

* Uzupełnienia luk:
  1. async
  2. await
  3. dalej / bez przeszkód (równolegle)
  4. try...catch
