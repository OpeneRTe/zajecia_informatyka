# 14.3. React — spinner Bootstrapa podczas pobierania danych

**Klasa 4P · 30 minut · Tutorial do [lekcji 14](14_React_Hooki_useEffect_Fetch_API_async_await.md)**

Zbudujesz katalog sześciu produktów. Po otwarciu strony zobaczysz obracające się kółko i napis „Pobieram produkty…”. Gdy React otrzyma dane, w tym samym miejscu pojawią się karty. Sprawdzisz też, co zobaczy użytkownik, gdy serwer zwróci błąd.

## Sprawdź, co przysyła serwer

Otwórz [listę produktów w DummyJSON](https://dummyjson.com/products?limit=6&delay=3000). Parametr `limit=6` ogranicza wynik do sześciu produktów, a `delay=3000` opóźnia odpowiedź serwera o 3000 ms. Odszukaj nazwę pierwszego produktu w polu `title`.

W galerii z lekcji 14 po wykonaniu `response.json()` od razu mieliśmy tablicę. Tutaj odpowiedź zaczyna się od `{`. W środku obiektu znajdziesz pole `products`, którego wartością jest tablica. Dlatego w stanie zapiszemy **`data.products`**.

## Przygotuj projekt

Pracuj w kopii projektu React + Vite z lekcji 13, żeby zachować galerię. Jeśli Bootstrap jest już zainstalowany i zaimportowany, przejdź do etapu 1. W przeciwnym razie w terminalu w katalogu projektu wykonaj polecenie

```bash
npm install bootstrap@5.3
```

W pliku `src/main.jsx` dodaj do importów poniższą linię. Do działania spinnera wystarczy CSS Bootstrapa.

```jsx
import "bootstrap/dist/css/bootstrap.min.css";
```

## Etap 1. Pobierz i wyświetl produkty

Zastąp zawartość `src/App.jsx` poniższym kodem. Uruchom projekt poleceniem `npm run dev` i otwórz adres podany przez Vite.

```jsx
import { useState, useEffect } from "react";

function App() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    async function loadProducts() {
      const response = await fetch(
        "https://dummyjson.com/products?limit=6&delay=3000"
      );
      const data = await response.json();
      setProducts(data.products);
    }

    loadProducts();
  }, []);

  return (
    <div className="container mt-4">
      <h1>Katalog produktów</h1>

      <div className="row">
        {products.map(product => (
          <div className="col-md-4 mb-3" key={product.id}>
            <div className="card h-100">
              <div className="card-body">
                <h2 className="card-title h5">{product.title}</h2>
                <p>Cena: {product.price} $</p>
                <p>Ocena: {product.rating}</p>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;
```

**Sprawdź efekt.** Odśwież stronę. Najpierw zobaczysz sam nagłówek, a po około trzech sekundach sześć kart. Porównaj nazwę pierwszego produktu z odpowiedzią serwera.

Dlaczego pod nagłówkiem jest początkowo pusto?

1. Przy pierwszym renderowaniu `products` to pusta tablica, więc `map()` nie tworzy żadnej karty.
2. Po zamontowaniu komponentu `useEffect` uruchamia funkcję `loadProducts()`. Pierwsze `await` czeka na odpowiedź serwera, a drugie na odczytanie danych JSON.
3. `setProducts(data.products)` zapisuje tablicę w stanie. React ponownie wywołuje komponent i tym razem `map()` tworzy karty.

Skąd użytkownik ma wiedzieć, czy aplikacja nadal pobiera dane? W drugim etapie dodasz informację o ładowaniu.

## Etap 2. Dodaj spinner Bootstrapa i steruj jego widocznością za pomocą `&&`

Na lekcji 12 zapis `{showDescription && <p>Opis</p>}` pokazywał opis, gdy przełącznik był włączony. Teraz zastosujesz tę samą zasadę. Wartość zmieni funkcja pobierająca dane.

**Krok 1.** Pod deklaracją stanu `products`, przed `useEffect`, dodaj stan `loading`. Zacznij od `true`, aby spinner pojawił się od razu.

```jsx
const [loading, setLoading] = useState(true);
```

**Krok 2.** W istniejącym `return`, między nagłówkiem `<h1>` a wierszem kart `<div className="row">`, wstaw poniższy fragment.

```jsx
{loading && (
  <div className="text-center my-5">
    <div className="spinner-border text-primary" role="status">
      <span className="visually-hidden">Ładowanie...</span>
    </div>
    <p className="mt-3">Trwa pobieranie produktów...</p>
  </div>
)}
```

Zapisz plik i odśwież stronę. Na razie spinner obraca się nawet po pojawieniu się kart. Którą wartość trzeba zmienić, żeby zniknął?

| Klasa Bootstrapa | Co robi? |
|---|---|
| `text-center` | Wyśrodkowuje spinner i tekst. |
| `my-5` | Dodaje odstęp nad i pod całą grupą. |
| `spinner-border` | Tworzy animowane kółko. |
| `text-primary` | Nadaje mu domyślny niebieski kolor. |
| `visually-hidden` | Ukrywa tekst wizualnie, pozostawiając go dla czytników ekranu. |
| `mt-3` | Dodaje odstęp nad akapitem. |

**Krok 3.** W funkcji `loadProducts` dopisz jedną linię bezpośrednio po `setProducts(data.products);`.

```jsx
setLoading(false);
```

**Sprawdź efekt.** Odśwież stronę. Gdy `loading` zmienia się na `false`, React pomija cały fragment po prawej stronie `&&`. Nagłówek pozostaje widoczny, spinner znika i pojawiają się karty.

Zmień `delay=3000` na `delay=5000` i odśwież stronę. Parametr `delay` opóźnia odpowiedź serwera. O ukryciu spinnera decyduje wykonanie `setLoading(false)`. Przywróć `delay=3000`.

## Etap 3. Obsłuż błąd pobierania i pustą listę

Jeśli połączenie zostanie przerwane, funkcja z etapu 2 może zakończyć się przed wykonaniem `setLoading(false)`. Użytkownik będzie wtedy widział spinner bez końca.

**Krok 1.** Pod deklaracją stanu `loading` dodaj trzeci stan.

```jsx
const [error, setError] = useState(false);
```

**Krok 2.** Wewnątrz `useEffect` zastąp całą definicję funkcji `loadProducts` poniższym kodem. Pozostaw pod nią wywołanie `loadProducts();`.

```jsx
async function loadProducts() {
  try {
    const response = await fetch(
      "https://dummyjson.com/products?limit=6&delay=3000"
    );

    if (!response.ok) {
      throw new Error("Błąd pobierania danych");
    }

    const data = await response.json();
    setProducts(data.products);
  } catch {
    setError(true);
  }

  setLoading(false);
}
```

Przy odpowiedzi HTTP 404 `response.ok` ma wartość `false`. Instrukcja `throw` przenosi wykonanie do `catch`, gdzie ustawiamy `error` na `true`. Po udanym pobraniu oraz po obsłużeniu błędu wykonuje się ta sama instrukcja `setLoading(false)`.

**Krok 3.** W tym samym `return`, pod całym warunkiem ze spinnerem i przed wierszem kart, dodaj dwa komunikaty.

```jsx
{error && (
  <div className="alert alert-danger" role="alert">
    Nie udało się pobrać produktów.
  </div>
)}

{!loading && !error && products.length === 0 && (
  <p>Brak produktów do wyświetlenia.</p>
)}
```

Przeczytaj drugi warunek od lewej do prawej. Znak `!` oznacza zaprzeczenie. Komunikat o braku produktów pojawi się, gdy **ładowanie się zakończyło** (`!loading`), **nie wystąpił błąd** (`!error`) i **tablica jest pusta** (`products.length === 0`). Tak jak na lekcji 13 wszystkie warunki połączone przez `&&` muszą być spełnione jednocześnie.

### Sprawdź cztery widoki

Otwórz narzędzia deweloperskie klawiszem F12 i wybierz **Sieć (Network) → Fetch/XHR**. Przed każdą próbą przywróć kod z końca etapu 3, zapisz zmianę i odśwież stronę.

| Próba | Co zrobić? | Co zobaczysz? |
|---|---|---|
| Ładowanie | Obserwuj stronę zaraz po odświeżeniu. | Nagłówek, spinner i napis „Trwa pobieranie produktów...”. |
| Sukces | Poczekaj na odpowiedź. | Spinner znika, pojawia się sześć kart. |
| Pusta lista | Zastąp `setProducts(data.products);` przez `setProducts([]);`, aby zasymulować pusty wynik. | Po zakończeniu ładowania pojawia się „Brak produktów do wyświetlenia.” |
| Błąd HTTP | W `fetch` podmień adres na `"https://dummyjson.com/http/404"`. | Spinner znika, a pod nagłówkiem pojawia się czerwony komunikat błędu. |

Po próbach przywróć adres produktów i `setProducts(data.products);`. W trybie programistycznym React Strict Mode może uruchomić efekt dwukrotnie. W panelu sieci możesz wtedy zobaczyć dwa żądania.

**Zadanie samodzielne.** Pobierz trzy produkty i zmień kolor spinnera na zielony. Wyjaśnij, dlaczego na początku ładowania komunikat o pustej liście jest ukryty, chociaż `products.length` wynosi 0.

## Pełny kod `src/App.jsx` po trzech etapach

Porównaj swój plik z poniższą wersją. Komponent ma jeden `return`. Nagłówek jest zawsze widoczny, a o wyświetleniu spinnera i komunikatów decydują warunki w JSX.

```jsx
import { useState, useEffect } from "react";

function App() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(false);

  useEffect(() => {
    async function loadProducts() {
      try {
        const response = await fetch(
          "https://dummyjson.com/products?limit=6&delay=3000"
        );

        if (!response.ok) {
          throw new Error("Błąd pobierania danych");
        }

        const data = await response.json();
        setProducts(data.products);
      } catch {
        setError(true);
      }

      setLoading(false);
    }

    loadProducts();
  }, []);

  return (
    <div className="container mt-4">
      <h1>Katalog produktów</h1>

      {loading && (
        <div className="text-center my-5">
          <div className="spinner-border text-primary" role="status">
            <span className="visually-hidden">Ładowanie...</span>
          </div>
          <p className="mt-3">Trwa pobieranie produktów...</p>
        </div>
      )}

      {error && (
        <div className="alert alert-danger" role="alert">
          Nie udało się pobrać produktów.
        </div>
      )}

      {!loading && !error && products.length === 0 && (
        <p>Brak produktów do wyświetlenia.</p>
      )}

      <div className="row">
        {products.map(product => (
          <div className="col-md-4 mb-3" key={product.id}>
            <div className="card h-100">
              <div className="card-body">
                <h2 className="card-title h5">{product.title}</h2>
                <p>Cena: {product.price} $</p>
                <p>Ocena: {product.rating}</p>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;
```

## Jak wykorzystać spinner w galerii z lekcji 14?

Galeria przechowuje stan ładowania w zmiennej `status`. W jej głównym `return` zastosuj warunek `{status === "loading" && (...)}` i w miejsce `...` wstaw element `<div>` ze spinnerem z etapu 2. Zmień napis na „Pobieram opisy zdjęć…”. Usuń wcześniejszy osobny `return` dla ładowania i pokazuj zawartość galerii dopiero przy `status === "ready"`.

Przy lokalnym `/photos.json` spinner może tylko mignąć. W panelu **Sieć** włącz ograniczenie prędkości do 3G i odśwież stronę. Po próbie wyłącz ograniczenie. Spinner znika po pobraniu **opisów zdjęć**. Same obrazy mogą jeszcze się wczytywać.

## Dokumentacja

- [DummyJSON — opóźnienie odpowiedzi](https://dummyjson.com/docs)
- [DummyJSON — testowe kody HTTP](https://dummyjson.com/docs/http)
- [DummyJSON — struktura listy produktów](https://dummyjson.com/docs/products)
- [Bootstrap 5.3 — warianty spinnera](https://getbootstrap.com/docs/5.3/components/spinners/)
