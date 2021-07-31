**TYTUŁ:**
Możliwość wysłania niepoprawnego adresu e-mail za pomocą CURL

***

**ŚRODOWISKO:**
System Windows 10 Pro
Przeglądarka Opera Wersja:77.0.4054.277
Przeglądarka Chrome Wersja 92.0.4515.107
Przeglądarka Firefox Wersja 90.0.2 (64 bity)

**PRIORYTET:**
P2

**WAŻNOŚĆ:**
S3

**WARUNEK WSTĘPNY:**
Otwarta strona z formularzem

**DANE TESTOWE:**
<pre>
Imię: Zenek
Nazwisko: Ogórek
E-mail: sa@wp.pl
Telefon: 500500500
Pesel: 55050304369
Numer i seria dowodu osobistego: YJV305233
Data urodzenia: 2021-07-01
</pre>

**KROKI:**
1. Przejdź na stronę formularza "Formularz testowy":https://app.bluealert.pl/ba/form/formularz-testowy
2. Wypełnij pola formularza (Dana testowe)
3. Otwórz DevTools, a następnie przejdź do zakładki "Network"
4. Kliknij PPM na ostatnią wartość "validation", a następnie wybierz "Copy as cURL"
5. Otwórz konsolę i wklej skopiowaną we wcześniejszym kroku zawartość
6. W ostatnich liniach znajdują się dane do wysłania, zmodyfikuj adres e-mail tak aby był niepoprawny np. usuń znak "@"
7. Naciśnij ENTER aby wysłać

**AKTUALNY REZULTAT:**
Istnieje możliwość przesłania niepoprawnego adresu e-mail bezpośrednio do back-endu za pomocą cURL

**OCZEKIWANY REZULTAT:**
Brak możliwości przesłania niepoprawnego adresu e-mail bezpośrednio do back-endu za pomocą cURL

**ZRZUTY EKRANU:**
Brak

**UWAGI:**