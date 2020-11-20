Welcome to the BankingApp wiki!

# **I. Wymagania funkcjonalne**
## 1) utworzenie nowego konta

Każde konto posiada przypisane:
* unikalny numer karty 
* PIN pełniący rolę niejako hasła do logowania
* Saldo konta – informuje ile środków jest na koncie

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/card.png)

Numer karty 
* składa się z 16 cyfr. 
* Zakładamy, że pierwsze sześć cyfr, czyli Bank Identification Number (BIN) jest równe 400000.
* Zakładamy, że numer karty jest generowany zgodnie z algorytmem Lunha: https://pl.wikipedia.org/wiki/Algorytm_Luhna

PIN 
* składa się z 4 znaków
* mogą to być tylko cyfry(0-9).

Saldo
* zaraz po założeniu nowego konta równe zero

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/2%20generowanie%20nowego%20konta.png)

Widok wygenerowanego konta w aplikacji

## 2) logowanie

Podczas logowania użytkownik musi podać:
* Nr karty
* PIN przypisany do danej karty

Aby doszło do zalogowania do aplikacji muszą zostać spełnione 2 warunki

Warunek 1 
* W pierwszej kolejności sprawdzane jest czy nr karty podany przez użytkownika znajduje się  w systemie(w tym przypadku plik z listą kont). Jeżeli warunek nie jest spełniony logowanie kończy się niepowodzeniem.

Warunek 2 (Sprawdzany tylko, gdy warunek 1 jest spełniony)
* Jeżeli takie konto(z warunku 1) znajduje się w systemie sprawdzone zostanie czy podany przez użytkownika PIN jest zgodny z PINem w systemie odpowiadającym danemu numerowi karty.

Jeżeli operacja logowania kończy się niepowodzeniem użytkownik musi zostać o tym poinformowany odpowiednim komunikatem. Użytkownik nie jest poinformowany czy nie został spełniony warunek 1, czy warunek 2. Komunikat mówi tylko o niepowodzeniu logowania.

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/3%20Nieudane%20logowanie.png)

Nieudane logowanie - widok z aplikacji


## Zarządzanie kontem(operacje na koncie):

Jeżeli proces logowania przebiegnie pomyślnie nastąpi przejście do ekranu aplikacji odpowiedzialnego za zarządznie kontem

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/4b%20Udane%20logowanie.png)

ekran aplikacji po zalogowaniu

Tutaj mamy 3 funkcjonalności
* sprawdzenie salda,
* dokonanie wpłaty,
* dokonanie wypłaty

## 3) sprawdzanie salda
* aplikacja umożliwia użytkownikowi śledzenie "na żywo" stanu jego konta,
* przy pierwszym zalogowaniu saldo ma być równe 0,
* po dokonaniu operacji wpłaty lub wypłaty Saldo ulega zmianie,
* po wylogowaniu i ponownym zalogowaniu Saldo powinno być takie samo jak w stanie przed wylogowaniem,
* podobnie jak punkt wyżej w przypadku wyłączenia i ponownego uruchomienia aplikacji

## 4) dokonanie wpłaty
* użytkownik podaję kwotę, którą chce wpłacić,
* kwota po zatwierdzeniu operacji powiększa saldo,
* użytkownik może podać tylko liczbę większą od zera,
* użytkownik może podać liczbę z maksymalnie 2 miejsca po przecinku

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/5a%20Wp%C5%82ata.png)

Dokonywanie wpłaty w aplikacji cz.I

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/5b%20Wp%C5%82ata.png)
 

Dokonywanie wpłaty w aplikacji cz.II

## 5) dokonanie wypłaty
* użytkownik podaję kwotę, którą chce wypłacić,
* kwota po zatwierdzeniu operacji pomniejsza saldo (możliwe jest dokonanie debetu - slado jest liczą ujemną),
* użytkownik może podać tylko liczbę większą od zera,
* użytkownik może podać liczbę z maksymalnie 2 miejsca po przecinku

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/6a%20Wyp%C5%82ata.png)


Dokonywanie wypłaty w aplikacji cz.I

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/6b%20Wyp%C5%82ata.png)

Dokonywanie wypłaty w aplikacji cz.II

# **II. Wymagania niefunkcjonalne.**
1) niezawodność aplikacji- aplikacja stworzona w taki sposób, żeby weliminować jak największą ilość błędów(np. w pole PIN można wpisać tylko maksymalnie 4 znaki i tylko cyfry)
2) docelowo odnotowywanie wszystkich operacji w logach
3) interfejs apliakcji wykonany w czytelny dla użytkownika (np. formatowanie pola do wprowadznia numeru karty "#### #### #### ####")

# **III. Diagram klas**
![diagram-klas](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/class-diagram.png)

# **IV. Diagram przypadków użycia**
![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/Diagram%20przypadk%C3%B3w%20u%C5%BCycia.png)

# **V. Flow aplikacji**

0) po włączeniu aplikacji pojawia się ekran

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/0%20ekran%20po%20w%C5%82%C4%85czeniu.png)

1) Wprowadznie danych do logowania

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/1%20Logowanie.png)

2) Logowanie nieudane

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/3%20Nieudane%20logowanie.png)

3) Generowanie nowego konta - numer kary + kod PIN

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/2%20generowanie%20nowego%20konta.png)

4) Powrót do ekranu logowania i podanie poprawnych danych

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/4a%20Udane%20logowanie.png)

5) Poprawnie zalogowanie - przejście do ekranu Konto

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/4b%20Udane%20logowanie.png)

6) Dokonanie wpłaty - po wciśnieciu przycisku "Wpłata" rozwinął się panel wpłaty,

następnie wpisana zostaje kwota 450 i wciśniety zostaje przycisk "Zatwierdź"

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/5a%20Wp%C5%82ata.png)

7) Po dokonaniu wpłaty "Saldo" zostaje uaktualnione, a panel wpłaty/wypłaty zostaje ukryty

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/5b%20Wp%C5%82ata.png)

8) Analogicznie dokonujemy wypłaty

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/6a%20Wyp%C5%82ata.png)

9) Po dokonaniu wypłaty "Saldo" zostaje uaktualnione, a panel wpłaty/wypłaty zostaje ukryty

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/6b%20Wyp%C5%82ata.png)

10) Ekran po wylogowaniu

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/7%20po%20wylogowaniu.png)

11) Po ponownym zalogowaniu widzimy, że zmiany został zapisane

![](https://github.com/tomekk85/BankingApp/blob/master/src/main/resources/obrazki%20do%20wiki/9%20po%20zalogowaniu.png)