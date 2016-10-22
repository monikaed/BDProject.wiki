1	Wstęp
Projektowany system to webowa aplikacja, pozwalająca na zarządzanie hurtownią spożywczą. Aplikacja pozwala na obsługę zamówień klientów,  automatyczną obsługę dostawy, kontrolę i zaopatrzenie magazynu hurtowni, a także ewidencję pracowników.
Zadania systemu:
•	Sprzedaż towarów  klientom
•	Dostawa do klienta
•	Kontrola zapasów w magazynie
•	Zamawianie towarów u dostawcy

1.1	Opis użytkowników sytemu i zewnętrznych podsystemów.
Sprzedawca  – wprowadza i obsługuje zamówienie od klientów przypisanych do jego regionów,  wybiera sposób dostawy do klienta, wystawia faktury, wprowadza dane nowych klientów do systemu.
Magazynier – kontroluje stan magazynu, zamawia produkty od dostawców.
Administrator – dodaje nowych pracowników do systemu, przypisuje dany region do pracownika.
Podsystemy zewnętrze – obsługa płatności i finansów firmy.

1.2	Opis produktu

Obsługa zamówień – pozwala na wprowadzanie i edycję zamówień oraz ustalenie sposobu dostawy.
Zarządzanie magazynem – informowanie o kończących się produktach, zamawianie produktów  u dostawcy.
Zarządzanie kadrami – dodawanie i usuwanie pracowników, przypisywanie stanowiska, przypisywanie regionu do pracownika, raportowanie osiągnięć pracowników.

1.3	Wymagania funkcjonalne:
Wszyscy użytkownicy
1)	Logowanie do systemu.
Sprzedawca:
1)	Wprowadzanie, wyszukiwanie, edycja i usuwanie danych klienta
2)	Wprowadzanie, wyszukiwanie, edycja i usuwanie zamówień.

3)	Generowanie faktur.
4)	Naliczanie rabatów.

Magazynier:
1)	Wprowadzanie, wyszukiwanie, edycja i usuwanie ilości towaru dostępnego w magazynie
2)	Kontrola zapotrzebowania na konkretne produkty
3)	Zamawianie produktów u dostawców
4)	Generowanie raportów o stanie magazynu.

Administrator:
1)	Wprowadzanie, wyszukiwanie, edycja i usuwanie danych pracowników.
2)	Wprowadzanie, wyszukiwanie, edycja i usuwanie nowych towarów.
3)	Ustalanie ceny towarów
4)	Generowanie raportów sprzedaży.

2	Przypadki użycia.
 

 


 

 

UC01
Logowanie do systemu
Aktor: pracownik
Warunek początkowy: aktor nie jest zalogowany do systemu.
Scenariusz
Scenariusz: 
1.	System wyświetla okno z polem login i hasło.
2.	Aktor podaje swój login i hasło.
3.	System pozytywnie weryfikuje aktora.
Scenariusz alternatywny:
Ad2.	Dane logowania niepoprawne, powrót do punktu 1


UC02
Tworzenie konta nowego klienta
Aktor: sprzedawca
Warunek początkowy: aktor jest zalogowany do systemu.
Scenariusz:
1.	Wybranie opcji dodaj klienta.
2.	Wpisanie wymaganych danych klienta.
3.	Zatwierdzenie danych.
Scenariusz alternatywny:
Ad3. Klient już istnieje w bazie powrót do pkt. 1.

UC03
Edycja danych klienta
Aktor: sprzedawca
Warunek początkowy: aktor jest zalogowany do systemu.
Scenariusz:
1.	Wyszukanie klienta.
2.	Wybranie opcji edycji danych.
3.	Wprowadzenie nowych danych.
4.	Zatwierdzenie.
Scenariusz alternatywny:
	Ad1.	Brak klienta w bazie powrót do punktu 1.
UC04
Usunięcie klienta
Aktor: sprzedawca
Warunek początkowy: aktor jest zalogowany do systemu.
Scenariusz:
1.	Wyszukanie klienta.
2.	Wybranie opcji usuń konto.
3.	Zatwierdzenie.
Scenariusz alternatywny:
	Ad1.	Brak klienta w bazie powrót do punktu 1.
	Ad2. 	Nieuregulowane należności powrót do pkt2

UC05
Tworzenie nowego zamówienia
Aktor: sprzedawca
Warunek początkowy: aktor jest zalogowany do systemu.
Scenariusz:
1.	Wybór klienta.
2.	Wybranie opcji nowe zamówienie.
3.	Wyszukanie towaru.
4.	Wpisanie ilości towaru.
5.	Wybranie formy dostawy.
6.	Wprowadzenie statusu płatności.
Scenariusz alternatywny:
	Ad1.	Brak klienta w bazie powrót do punktu 1.
	Ad4. 	Brak towaru, anulowanie zamówienia lub rezerwacja w magazynie.
	
3	Architektura systemu
3.1	Założenia  i cele architekturalne
System został zaimplementowany zgodnie z trójwarstwową architekturą typu klient-serwer, która składa się z aplikacji webowej (klient), bazy danych oraz serwera http stanowiącego warstwę pośrednią.
Aplikacja webowa (klient): jest uruchamiana za pomocą dowolnej przeglądarki WWW; jest to tzw. warstwa prezentacji – interfejs użytkownika.
Serwer http: stanowi tzw. warstwę logiki biznesowej – koordynuje pracę aplikacji, przetwarza żądania użytkowników, aplikuje reguły logiczne i dokonuje obliczeń. Ponadto przekazuje dane pomiędzy otaczającymi ją warstwami.
Baza danych: tzw. warstwa danych – główną funkcją dla tej warstwy jest przechowywanie danych, które wcześniej zostały w niej zapisane. Stąd pobierane są dane do warstwy logiki biznesowej i ostatecznie do użytkownika.


3.2	Model logiczny – diagram klas

 
