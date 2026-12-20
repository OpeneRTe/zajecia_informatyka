# Sekretna wiadomość od Świętego Mikołaja

**Python • Karta pracy • 45 minut • 15 pkt + 3 pkt dodatkowe**

Do odjazdu sań zostało 45 minut, a anioły pomagające Świętemu Mikołajowi wciąż szukają ostatniego worka z prezentami. Wreszcie przychodzi wiadomość ze stajni.

> SRG FKRLQND  
> Klucz 3

— Wiem, gdzie jest worek! — woła anioł Gabryś. — To znaczy… będę wiedział, jak tylko ktoś naprawi pocztę.

Jeden z aniołów przypadkiem skasował część programu. **Pomóż aniołom odczytać wiadomość i odnaleźć prezenty przed odjazdem sań.**

## Przypomnienie wiadomości

Każdy znak ma swój numer. W Pythonie funkcje `ord()` i `chr()` korzystają z Unicode. Pierwsze 128 kodów (od 0 do 127) jest zgodnych z ASCII.

| Wyrażenie | Wynik | Co się dzieje? |
|---|---|---|
| `ord("A")` | `65` | Zamieniamy znak na liczbę. |
| `chr(65)` | `"A"` | Zamieniamy liczbę na znak. |
| `chr(ord("A") + 2)` | `"C"` | Przesuwamy się o dwa kody do przodu. |
| `chr(ord("C") - 2)` | `"A"` | Wracamy o dwa kody. |
| `"*" * 3` | `"***"` | Powtarzamy napis trzy razy. |

- `input()` zwraca napis. Jeśli potrzebujesz liczby całkowitej, użyj `int(input())`.
- `for znak in napis:` przechodzi kolejno przez wszystkie znaki, także spacje.
- `for i in range(1, 6):` wykonuje pięć obiegów dla liczb od 1 do 5.
- `if`, `elif` i `else` pozwalają wybrać, które instrukcje wykonać.
- `while` powtarza instrukcje, dopóki warunek jest prawdziwy. Pamiętaj o wcięciach.

## Kod na start

Zapisz kod w pliku `mikolaj.py`. Uruchom go najpierw dla `KOT`, a potem dla `HO HO HO`.

```python
print("Poczta Świętego Mikołaja")
wiadomosc = input("Podaj wiadomość: ")
klucz = 3
wynik = ""

for znak in wiadomosc:
    kod = ord(znak)
    kod = kod + klucz
    wynik = wynik + chr(kod)

print("Wynik:", wynik)
```

**Zasady gry.** Pisz wielkimi literami bez polskich znaków. Przesuwamy kody znaków, więc po `Z` może pojawić się np. `[`. Przy odczytywaniu przepisz wynik dokładnie. Przyjmij, że użytkownik wpisuje liczby całkowite tam, gdzie program o nie prosi.

## Zadania

Wszystkie zmiany wprowadzaj w pliku `mikolaj.py`.

### 1. Własny klucz · 2 pkt

Zastąp stałą wartość 3 pytaniem o klucz. Sprawdź, czy dla słowa `KOT` i klucza 2 otrzymasz `MQV`.

### 2. Gdzie zniknęły spacje? · 2 pkt

Wpisz `HO HO HO` i wybierz klucz 3. Zauważ, że zamiast spacji w wyniku pojawiają się znaki `#`.

**Twoim zadaniem jest poprawić program tak, aby spacje zawsze pozostawały spacjami, niezależnie od wybranego klucza.**

**Podpowiedź**

W pętli sprawdź za pomocą `if`, czy bieżący znak jest spacją. Jeśli tak, dopisz ją do wyniku bez zmian. Pozostałe znaki przesuń o podany klucz.

**Test.** Dla `HO HO HO` i klucza 1 program powinien wypisać `IP IP IP`.

### 3. Odczytywanie wiadomości · 3 pkt

Wpisz `KOT` i wybierz klucz 3. Otrzymasz `NRW`. Teraz wpisz `NRW` i ponownie wybierz klucz 3. Czy udało Ci się odzyskać słowo `KOT`?

**Twoim zadaniem jest dodać możliwość wyboru między szyfrowaniem (1) a odszyfrowywaniem (2). W obu trybach spacje mają pozostać bez zmian.**

**Podpowiedź**

Przed pobraniem wiadomości zapytaj o tryb pracy. Użyj `if` i `else`. Podczas szyfrowania dodawaj klucz do kodu znaku, a podczas odszyfrowywania odejmuj go.

**Test.** Wybierz 2, wpisz `NRW` i podaj klucz 3. Oczekiwany wynik to `KOT`.

**Gdzie jest worek?** Odczytaj teraz wiadomość ze stajni, używając klucza 3. Zapisz odpowiedź w komentarzu na początku pliku. Zacznij komentarz znakiem `#`.

### 4. Sprawdzanie klucza · 2 pkt

Anioły ustaliły, że będą używać kluczy od 1 do 10. Spróbuj jednak wpisać 15. Zauważ, że program przyjmuje tę liczbę bez ostrzeżenia.

**Twoim zadaniem jest poprawić program tak, aby przyjmował tylko klucze od 1 do 10 włącznie. Po każdej pomyłce ma wyświetlić komunikat i ponownie zapytać o klucz.**

**Podpowiedź**

Użyj pętli `while`. Powtarzaj pytanie, dopóki klucz jest mniejszy od 1 lub większy od 10. W Pythonie słowo „lub” zapisujemy jako `or`.

**Test.** Wpisz kolejno 15, 0 i 3. Program powinien dwukrotnie wyświetlić komunikat o błędzie i przyjąć liczbę 3. Sprawdź też, czy akceptuje 1 i 10.

### 5. Choinka dla aniołów · 3 pkt

Gabryś chce ozdobić ekran poczty choinką. Na małym ekranie zmieszczą się tylko trzy piętra gałązek, a na dużym nawet dziesięć.

**Twoim zadaniem jest dopisać fragment programu, który zapyta o wysokość choinki i narysuje ją z gwiazdek. Pod gałązkami dodaj pień na środku. Pień nie wlicza się do wysokości.**

**Podpowiedź**

Użyj pętli `for` oraz znaków `chr(32)` (spacja), `chr(42)` (gwiazdka) i `chr(124)` (pień). Zacznij od jednej gwiazdki. W każdym kolejnym rzędzie umieść o jedną spację mniej i o dwie gwiazdki więcej.

**Test.** Wpisz 5. Porównaj swoją choinkę z poniższym wzorem.

```text
    *
   ***
  *****
 *******
*********
    |
```

### 6. Menu poczty · 3 pkt

Gabryś chce tylko narysować choinkę, a program najpierw pyta go o wiadomość i klucz. Jak pozwolić mu od razu wybrać rysowanie?

**Twoim zadaniem jest połączyć wszystkie części programu w jedno menu. Po wykonaniu wybranej czynności program ma ponownie wyświetlić menu. Tylko opcja 4 kończy pracę.**

```text
1. Zaszyfruj wiadomość
2. Odszyfruj wiadomość
3. Narysuj choinkę
4. Zakończ program
```

**Podpowiedź**

Umieść menu w pętli `while`. Za pomocą `if`, `elif` i `else` wybierz odpowiedni fragment kodu. Jeśli użytkownik wpisze numer spoza menu, wyświetl komunikat o błędzie.

**Test.** Wybierz kolejno 3, 9 i 4. Przy opcji 3 program powinien zapytać tylko o wysokość, narysować choinkę i wrócić do menu. Po wpisaniu 9 powinien zgłosić błąd i znów pokazać menu. Po wpisaniu 4 powinien zakończyć pracę.

### Dla chętnych. Kartka z życzeniami · +3 pkt

Sanie ruszyły na czas! Na pożegnanie anioły zostawiły Ci kartkę. Zamiast liter widzisz na niej liczby.

```python
kody = [87, 69, 83, 79, 76, 89, 67, 72, 32, 83, 87, 73, 65, 84]
```

**Twoim zadaniem jest dodać do menu opcję 5, która zamieni kody ASCII na znaki i wyświetli życzenia w ramce z gwiazdek.**

**Podpowiedź**

Zacznij od pustego napisu `napis = ""`. W pętli `for kod in kody:` dopisuj do niego kolejne znaki, używając `chr(kod)`. Po obu stronach życzeń umieść po jednej spacji i gwiazdce. Funkcja `len(napis)` zwraca liczbę znaków w napisie. Do szerokości ramki dolicz jeszcze cztery znaki.

**Test.** Wybierz opcję 5. Sprawdź, czy widzisz dwa słowa oddzielone spacją i czy każdy z trzech wierszy kartki ma 18 znaków. Po wyświetleniu kartki program powinien wrócić do menu.

**Oddaj plik `mikolaj.py`.** Przed oddaniem sprawdź, czy w jednym uruchomieniu możesz wysłać wiadomość, odczytać ją, narysować choinkę i zakończyć program.
