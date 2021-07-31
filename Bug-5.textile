**TYTUŁ:**
Nieprawidłowa treść komunikatu informacyjnego przy polu "PESEL" formularza

***

**ŚRODOWISKO:**
System Windows 10 Pro
Przeglądarka Opera Wersja:77.0.4054.277
Przeglądarka Chrome Wersja 92.0.4515.107
Przeglądarka Firefox Wersja 90.0.2 (64 bity)

**PRIORYTET:**
P4

**WAŻNOŚĆ:**
S5

**WARUNEK WSTĘPNY:**
Otwarta strona z formularzem

**DANE TESTOWE:**
Brak

**KROKI:**
1. Przejdź na stronę formularza "Formularz testowy":https://app.bluealert.pl/ba/form/formularz-testowy
2. Otwórz DevTools na stronie formularza, a następnie przejdź do zakładki "Console"

**AKTUALNY REZULTAT:**
W zakładce "Console" wyświetlany jest błąd:
"Uncaught TypeError: Cannot read property 'then' of undefined"

**OCZEKIWANY REZULTAT:**
Brak błędów w zakładce "Console"

**ZRZUTY EKRANU:**

[Console error](https://github.com/KamiloF/Cloud-Services---Form-bugs/blob/4b543a5e3c9089888594b85e14df4c5177b4ac17/images/Console%20error.JPG)

**UWAGI:**
Brak