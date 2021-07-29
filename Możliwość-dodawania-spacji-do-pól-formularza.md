**TYTUŁ:**
Możliwość dodawania spacji do pól formularza

***

**ŚRODOWISKO:**
System Windows 10 Pro
Przeglądarka Opera Wersja:77.0.4054.277

**PRIORYTET:**
P2

**WAŻNOŚĆ:**
S5

**WARUNEK WSTĘPNY:**
Otwarta strona z formularzem oraz pola formularza wypełnione (Dane testowe)

**DANE TESTOWE:**
Imię: {   Zenek   ;Zenek   ;   Zenek; Ze   nek;  Z e n e k ;}
Nazwisko: {   Ogórek   ; Ogórek   ;   Ogórek; Og   órek;  O g ó r e k ;}
E-mail: sa@wp.pl
Telefon: {   500500500   ; 500500500   ;    500500500;}
Pesel: 55050304369
Numer i seria dowodu osobistego: {   YJV305233   ; YJV305233   ;    YJV305233; YJV30   5233;  Y J V 3 0 5 2 3 3 ;}
Data urodzenia: 2021-07-01

**KROKI:**
1. Przejdź na stronę formularza https://app.bluealert.pl/ba/form/formularz-testowy
2. Wypełnij pola formularza (Dana testowe)
3. Kliknij przycisk "Dalej"

**AKTUALNY REZULTAT:**
W polach: Imię, Nazwisko, Numer i seria dowodu osobistego, można dodać spacje przed, po oraz rozdzielić spacjami wpisywaną wartość.
W polu Telefon można dodać spacje przed i po wpisanym numerze telefonu.
Pola oznaczane są na zielono co oznacza, że tak podana wartość jest prawidłowa.

**OCZEKIWANY REZULTAT:**
Usuwanie spacji sprzed i po wpisywanej wartości w polach: Imię, Nazwisko, uwzględniając nazwiska dwuczłonowe np. Bachleda Curuś, tak aby nie usunąć wszystkiego po pierwszym członie nazwiska oraz nie połączyć członów.
Dodanie sprawdzania zawartości pola "Numer i seria dowodu osobistego" pod względem czy wpisano wartość w ciągu oraz usuwanie spacji sprzed i po.
Dodanie automatycznego usuwania spacji przed jak i po wpisywanej wartości w polu numer telefonu.

**ZRZUTY EKRANU:**
Brak

**UWAGI:**
