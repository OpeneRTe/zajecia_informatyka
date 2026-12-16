# Galeria zdjęć — co zobaczysz w konsoli?

**Klasa 4P · 45 minut · 18 pkt**  
Imię i nazwisko ....................................................  Klasa ................

Otwórz [laboratorium](14_1_Laboratorium.html) w przeglądarce lub wklejaj pojedyncze programy do konsoli na pustej stronie. Przed kolejnym przykładem odśwież stronę. Uwzględniaj tylko komunikaty z `console.log`.

1. Bez uruchamiania programu zapisz komunikaty razem z wartościami. Oddziel je strzałkami.
2. Przy każdym `await` zaznacz, która funkcja czeka i dokąd wraca sterowanie. Odpowiedz na pytania.
3. Odsłaniaj wynik po jednej linii. Przy pierwszej różnicy wyjaśnij, dlaczego program wykonał właśnie tę instrukcję. Zachowaj pierwotną prognozę.

Za każde zadanie możesz zdobyć 1 pkt za kolejność z wartościami i 1 pkt za uzasadnienie wraz z ewentualną poprawką.

## I. Kiedy funkcja oddaje sterowanie? · 23 min

[Powtórka z async i await](14_0_JavaScript_async_await_teoria.md). W zadaniach 2–4 `Promise.resolve()` tworzy już spełnioną obietnicę.

### 1. Czy gotowy wynik może poczekać?

```javascript
async function podpis() {
  console.log("B");
  return "Mak";
}

async function pokaz() {
  console.log("A");
  const nazwa = await podpis();
  console.log("C", nazwa);
}

pokaz();
console.log("D");
```

Która funkcja wykonuje się w chwili wypisania B? Gdzie wraca sterowanie, zanim pojawi się C?

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 2. Dwa zdjęcia, jedna konsola

```javascript
async function miniatura(nazwa) {
  console.log("Start", nazwa);
  await Promise.resolve();
  console.log("Gotowe", nazwa);
}

async function galeria() {
  miniatura("Mak");
  miniatura("Las");
  console.log("Po wywołaniach");
}

galeria();
console.log("Ekran");
```

W którym momencie obie funkcje miniatura czekają na wznowienie? Czy kolejność kończenia byłaby pewna przy dwóch niezależnych żądaniach sieciowych?

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 3. Co zmienią dwa dodatkowe await?

```javascript
async function miniatura(nazwa) {
  console.log("Start", nazwa);
  await Promise.resolve();
  console.log("Gotowe", nazwa);
}

async function galeria() {
  await miniatura("Mak");
  await miniatura("Las");
  console.log("Po wywołaniach");
}

galeria();
console.log("Ekran");
```

Porównaj z zadaniem 2. Który komunikat z wnętrza galerii przesunął się za obie miniatury? Dlaczego Ekran nadal pojawia się tak wcześnie?

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 4. Kto zmienił licznik?

```javascript
let pobrania = 35;

async function zapisz() {
  const przed = pobrania;
  console.log("Odczyt", przed);
  await Promise.resolve();
  pobrania = przed + 1;
  console.log("Zapis", pobrania);
}

zapisz();
zapisz();
console.log("Teraz", pobrania);
```

Zapisz osobno wartość przed dla każdego wywołania. Dlaczego dwa kliknięcia mogą dać tylko jeden przyrost? Zmień jedną linię tak, by końcowy licznik wynosił 37.

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 5. Błąd w środku galerii

```javascript
async function podpis(tekst) {
  console.log("B");
  if (!tekst) throw new Error("Brak podpisu");
  return tekst;
}

async function pokaz() {
  try {
    console.log("A");
    const wynik = await podpis("");
    console.log("C", wynik);
  } catch (blad) {
    console.log("D", blad.message);
  } finally {
    console.log("E");
  }
  console.log("F");
}

pokaz();
console.log("G");
```

Która litera zniknie? Czy D pojawi się przed G? Rozpisz też wariant z podpis("Mak"). Blok finally wykonuje się zarówno po sukcesie, jak i po błędzie.

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

## II. Co naprawdę zwraca fetch? · 22 min

[Teoria Fetch API — punkt 4](14_React_Hooki_useEffect_Fetch_API_async_await.md). W zadaniach 6–8 adres `data:` zawiera treść odpowiedzi. Przeglądarka wykonuje prawdziwe `fetch()` bez połączenia z serwerem. `encodeURIComponent` koduje tekst do umieszczenia w adresie. W zadaniu 9 funkcja testowa tworzy obiekt `Response` ze statusem 404, żeby każdy otrzymał ten sam wynik.

### 6. Kiedy znamy liczbę zdjęć?

```javascript
const url = 'data:application/json,' +
  encodeURIComponent('[{"alt":"Mak"},{"alt":"Las"}]');

async function wczytaj() {
  try {
    console.log("A");
    const odp = await fetch(url);
    console.log("B", odp.status);
    if (!odp.ok) throw new Error("HTTP " + odp.status);
    const dane = await odp.json();
    console.log("C", dane.length);
    console.log("D", dane[0].alt);
  } catch (blad) {
    console.log("E", blad.name);
  } finally {
    console.log("F");
  }
}

wczytaj();
console.log("G");
```

Który komunikat potwierdza uzyskanie odpowiedzi, a który odczyt tablicy? Ile razy wywołano fetch? Wyjaśnij położenie G.

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 7. Zaginione await

```javascript
const url = 'data:application/json,' +
  encodeURIComponent('[{"alt":"Mak"},{"alt":"Las"}]');

async function wczytaj() {
  try {
    console.log("A");
    const odp = await fetch(url);
    console.log("B", odp.status);
    if (!odp.ok) throw new Error("HTTP " + odp.status);
    const dane = odp.json();
    console.log("C", dane.length);
    console.log("D", dane[0].alt);
  } catch (blad) {
    console.log("E", blad.name);
  } finally {
    console.log("F");
  }
}

wczytaj();
console.log("G");
```

Znajdź różnicę względem zadania 6. Co przechowuje dane? Czy odczyt długości i odczyt podpisu zakończą się tak samo? Wskaż miejsce błędu i napraw kod.

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 8. Status 200 i błąd

```javascript
const url = 'data:application/json,' +
  encodeURIComponent('[{"alt":"Mak"},]');

async function wczytaj() {
  try {
    console.log("A");
    const odp = await fetch(url);
    console.log("B", odp.status);
    if (!odp.ok) throw new Error("HTTP " + odp.status);
    const dane = await odp.json();
    console.log("C", dane.length);
    console.log("D", dane[0].alt);
  } catch (blad) {
    console.log("E", blad.name);
  } finally {
    console.log("F");
  }
}

wczytaj();
console.log("G");
```

Porównaj treść z zadaniem 6. Które await zgłosi błąd? Czy sprawdzenie odp.ok wystarczy? Napraw dane, zachowując jedno zdjęcie.

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................

### 9. Czy 404 uruchamia catch?

```javascript
async function odpowiedzTestowa() {
  return new Response("[]", { status: 404 });
}

async function wczytaj() {
  try {
    const odp = await odpowiedzTestowa();
    console.log("A", odp.status, odp.ok);
    if (!odp.ok) throw new Error("HTTP " + odp.status);
    const dane = await odp.json();
    console.log("B", dane.length);
  } catch (blad) {
    console.log("C", blad.message);
  } finally {
    console.log("D");
  }
}

wczytaj();
console.log("E");
```

Która instrukcja kieruje wykonanie do catch? Przewidź wynik po usunięciu całej linii z if. Jak użytkownik mógłby wtedy błędnie zinterpretować pustą tablicę?

**Prognoza** ......................................................................................

**Wyjaśnienie** ..................................................................................

..........................................................................................................
