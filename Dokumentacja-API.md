## Dostęp do postów poprzez request GET do API - **https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=X** gdzie X to numer kategorii opisane niżej 
## ID kategorii można uzyskać poprzez zapytanie GET **https://dev.wp.eestec.pl/?rest_route=/wp/v2/categories&slug=cos** gdzie coś to nazwa kategorii którą chcecie wyszukać np. loga_partnerów 

## Do zapytania można dodać argumenty page i per_page aby ograniczyć liczbę postów pobieranych (szczególnie może być przydatne przy aktualnościach i blogu) np. https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=18&page=2&per_page=1 

Dodatkowo w `response` otrzymujemy dwa headery informujące o maksymalnej liczbie rekordów i stron
- `x-wp-total` - maksymalna ilość rekordów
- `x-wp-totalpages` - maksymalna ilość stron

## Kontakt -> hardcoding
Ta sekcja pozostaje statyczna cały rok więc najłatwiej ją zhardkodować 
- mail ogólny do zarządu zarzad@eestec.pl
- mail dla firm i innej współpracy wspolpraca@eestec.pl

## Sekcja dołącz od nas 
statyczny content z prostym przełącznikiem -> oddelegowane do frontendu 

## Informacje o możliwościach oraz sekcja 'O nas' 
te sekcje też są statyczne więc najłatwiej zahardkodować 

## Odnośniki do Social Mediów 
statyczny content, hardkodujemy

## Zmieniająca się informacja

### Sentencja
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=17

Dostajesz JSON zawierający 1 elementową listę z postem z sentencją
* Pole "title" -> Pole "rendered" -> tytuł sentencji 
* Pole "content" -> Pole "rendered" -> treść sentencji

### Przedstawienie teamów całorocznych 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=18

Dostajesz JSON zawierający 3 (może być 4 jak dodamy LITE) elementową listę z postami o każdym teamie
* Pole "title" -> Pole "rendered" -> tytuł opisujący team 
* Pole "content" -> Pole "rendered" -> treść postu o teamie 

### Przedstawienie Zarządu 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=19

Dostajesz JSON zawierający 1 elementową listę z postem o Zarządzie
* Pole "title" -> Pole "rendered" -> tytuł opisujący Zarząd (np. rok kadencji)
* Pole "content" -> Pole "rendered" -> treść postu o Zarządzie 

### Przedstawienie Osoby 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=20

Dostajesz JSON zawierający n elementową listę z postami o członkach
* Pole "title" -> Pole "rendered" -> tytuł np. Imię i Nazwisko członka z pozycją
* Pole "content" -> Pole "rendered" -> treść postu o członku   

Pobieranie konkretnej osoby i zmienianie oddelegowane na frontend

### Przedstawienie teamu lokalnego lub międzynarodowego 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=22

Dostajesz JSON zawierający n elementową listę z postami o teamach
* Pole "title" -> Pole "rendered" -> tytuł np. nazwa teamu 
* Pole "content" -> Pole "rendered" -> treść postu o teamie    

Pobieranie konkretnego teamu i zmienianie oddelegowane na frontend

### Przedstawienie Komitetu 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=23

Dostajesz JSON zawierający n elementową listę z komitetami 
* Pole "title" -> Pole "rendered" -> tytuł np. nazwa komitetu 
* Pole "content" -> Pole "rendered" -> treść postu o komitecie    

Pobieranie konkretnego komitetu i zmienianie oddelegowane na frontend

## Projekty 
W zależności od języka szukasz po `projekty` lub `projects`

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/categories?slug=projekty
> Dostajesz JSON'a zawierającego `1` elementową listę z szczegółami kategorii
> * Pole `id` -> prześlij wartość do poniższego zapytania

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts?categories={your_category_id}
> Dostajesz JSON zawierający `n` elementową listę z postami 
> * Pole `title` -> Pole `rendered` -> tytuł np. nazwa posta
> * Pole `content` -> Pole `rendered` -> treść postu

Na ten moment nie ma możliwości rozróżniania projektów

## Aktualności
W zależności od języka szukasz po `aktualnosci` lub `news`

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/categories?slug=aktualnosci
> Dostajesz JSON'a zawierającego `1` elementową listę z szczegółami kategorii
> * Pole `id` -> prześlij wartość do poniższego zapytania

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts?categories={your_category_id}
> Dostajesz JSON zawierający `n` elementową listę z postami 
> * Pole `title` -> Pole `rendered` -> tytuł np. nazwa posta
> * Pole `content` -> Pole `rendered` -> treść postu
> * Pole `date` -> data używana do sortowania    

## Blog Podróżniczy 
W zależności od języka szukasz po `blog-podrozniczy` lub `trip-blog`

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/categories?slug=blog-podrozniczy
> Dostajesz JSON'a zawierającego `1` elementową listę z szczegółami kategorii
> * Pole `id` -> prześlij wartość do poniższego zapytania

`GET` https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts?categories={your_category_id}
> Dostajesz JSON zawierający `n` elementową listę z postami 
> * Pole `title` -> Pole `rendered` -> tytuł np. nazwa posta
> * Pole `content` -> Pole `rendered` -> treść postu
> * Pole `date` -> data używana do sortowania    

## Loga Partnerów - 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=3

Dostajesz JSON zawierający n elementową listę z z postami w których są zdjęcia partnerów 
* Pole "title" -> Pole "rendered" -> tytuł np. nazwa partnera 
* Pole "content" -> Pole "rendered" -> htmlowy argument <img src ... np. <img src=\"https://dev.wp.eestec.pl/wp-content/uploads/2020/08/1200px-Adobe_XD_CC_icon.svg_-1024x998.png\" ... >

## Media  
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/media&search=cos

Gdzie po search= wysyłasz prefix do zdjęć. Prefixy trzeba będzie się umawiać jakie powinny być. 

Dostajesz JSON zawierający n elementową listę ze zdjęciami 
* Pole "guid" -> Pole "rendered" -> link do zdjęcia







