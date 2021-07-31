**TYTUŁ:**
Żartobliwy komunikat ukryty w sekcji 2 formularza

***

**ŚRODOWISKO:**
System Windows 10 Pro
Przeglądarka Opera Wersja:77.0.4054.277
Przeglądarka Chrome Wersja 92.0.4515.107
Przeglądarka Firefox Wersja 90.0.2 (64 bity)

**WERSJA APLIKACJI**
Brak

**PRIORYTET:**
P3

**WAŻNOŚĆ:**
S3

**WARUNEK WSTĘPNY:**
Otwarta strona z formularzem na sekcji 2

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
3. Kliknij przycisk "Dalej"
4. Otwórz DevTools na drugiej stronie formularza
5. W zakładce "Elements" odnajdź DIV o id="nightUnavailability_content"
6. Usuń wartość "hide" przypisaną do parametru "class" w tym divie
7. Obserwuj dolną część strony formularza

**AKTUALNY REZULTAT:**
Ad. 7. Pojawia się "żartobliwy" komunikat:
"Nocna niedostępność

Pomiędzy godziną 23:00 a 6:00 wniosek jest dostępny tylko dla wampirów.
Formularz działa w tym czasie wyłącznie w trybie podglądu – nie będziesz w stanie wysłać wniosku.

Zajrzyj z samego rana."

**OCZEKIWANY REZULTAT:**
Ad. 7. DIV z taką zawartością nie powinien znajdować się na stronie.

**ZRZUTY EKRANU:**

[Nocny komunikat 1](https://github.com/KamiloF/Cloud-Services---Form-bugs/blob/5310290b99550c86e7e59872cc3be50b2b7a54bc/images/Nocny%20komunikat%201.JPG)

[Nocny komunikat 2](https://github.com/KamiloF/Cloud-Services---Form-bugs/blob/5310290b99550c86e7e59872cc3be50b2b7a54bc/images/Nocny%20komunikat%202.JPG)

**UWAGI:**
Brak