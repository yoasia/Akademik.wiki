### Evgen:
	- konfiguracja node'a na wersje 8
	- usunac name i surname z users w db
	- dodac w db do users nr indeksu
	- zrobic nowa tabele defects (id defect, id user, title, descripiton, is done)
	
### Asia:
	- przerzucenie logowania na angulara

### Wladislaw:
	- wykonanie html i css do rejestracji uzytkownika

### Karol:
	- Poprawić skrypt rejestracji- user_type przyjmuje wartość int, a nie string [zrobione, nietestowane]
		- skrypt ma zwrocic uzytkownika w jsonie
        - po poprawnym zalogowaniu zwrocic plik html [<Asia> zrobione, nietestowane]
	- skrypt ktory sprawdza czy uzytkownik jest zalogowany [<Asia> zrobione, nietestowane]

	- Skonfigurować skrypt zwracający notyfikacje w jsonie - json ma mieć wcześniej ustaloną strukturę
        - Zglaszanie usterki (Zglaszanie, Edytowanie i Usuwanie)
        - Notyfikacje (Zglaszanie, Edytowanie i Usuwanie)

	
Notes:
- Na serwerze będzie teraz działał Node w wersji 8. Jeżeli w ciągu dwóch tygodni (9.11 - 23.11) będą jakieś problemy to przechodzimy na Node'a w wersji 6.
- from_frondend.json - plik z parametrami ktore fronend bedzie wysylac do backendu
