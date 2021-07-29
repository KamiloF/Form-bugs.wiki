**TYTUŁ:**
Brak walidacji między polami "Data urodzenia" oraz PESEL

***

**ŚRODOWISKO:**
System Windows 10 Pro
Przeglądarka Opera Wersja:77.0.4054.277

**PRIORYTET:**
P4

**WAŻNOŚĆ:**
S5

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
1. Przejdź na stronę formularza https://app.bluealert.pl/ba/form/formularz-testowy
2. Wypełnij pola formularza (Dana testowe)

**AKTUALNY REZULTAT:**
Pierwsze 6 cyfr numeru PESEL są datą urodzenia (RR-MM-DD). Brak sprawdzania czy zgadzają się one z wprowadzoną datą urodzenia.

**OCZEKIWANY REZULTAT:**
Pierwsze 6 cyfr numeru PESEL (RR-MM-DD) zgadzają się z datą urodzenia wprowadzoną w pole "Data urodzenia". Dodanie informacji o niepoprawności numeru PESEL oraz "Daty urodzenia" w przypadku niezgodności.

**ZRZUTY EKRANU:**
Brak

**UWAGI:**