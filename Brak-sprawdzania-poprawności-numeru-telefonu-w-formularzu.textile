**TYTUŁ:**
Brak sprawdzania poprawności numeru telefonu w formularzu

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
Telefon: {000000000; 111111111; 222222222; 333333333; 999999999}
Pesel: 55050304369
Numer i seria dowodu osobistego: YJV305233
Data urodzenia: 2021-07-01
</pre>

**KROKI:**
1. Przejdź na stronę formularza https://app.bluealert.pl/ba/form/formularz-testowy
2. Wypełnij pola formularza (Dana testowe)

**AKTUALNY REZULTAT:**
Możliwość wprowadzenia numeru telefonu w nieobsługiwanym zakresie numeracji (pierwsze 3-5 cyfr).

**OCZEKIWANY REZULTAT:**
Możliwość wprowadzenia numeru telefonu tylko w obsługiwanym zakresie numeracji. Dodanie informacji z prośbą o wprowadzenie poprawnego numeru telefonu.

**ZRZUTY EKRANU:**
Brak

**UWAGI:**
Obsługiwane zakresy numeracji są ogólnie dostępne w internecie.