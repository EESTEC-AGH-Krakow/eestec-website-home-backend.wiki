## Dostęp do postów poprzez request GET do API - **https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=X** gdzie X to numer kategorii opisane niżej 
## ID kategorii można uzyskać poprzez zapytanie GET **https://dev.wp.eestec.pl/?rest_route=/wp/v2/categories&slug=cos** gdzie coś to nazwa kategorii którą chcecie wyszukać np. loga_partnerów 
## Do zapytania można dodać argumenty page i per_page aby ograniczyć liczbę postów pobieranych (szczególnie może być przydatne przy aktualnościach i blogu) np. https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=18&page=2&per_page=1

## Kontakt -> hardcoding
Ta sekcja pozostaje statyczna cały rok więc najłatwiej ją zhardkodować 
- mail ogólny do zarządu zarzad@eestec.pl
- mail dla firm i innej współpracy wspolpraca@eestec.pl

## Zmieniająca się informacja

### Sentencja
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=17

Dostajesz JSON zawierający 1 elementową listę z postem z sentencją
* Pole "title" -> Pole "rendered" -> tytuł sentencji 
* Pole "excerpt" -> Pole "rendered" -> treść sentencji

### Przedstawienie teamów całorocznych 
Wysyłasz GET https://dev.wp.eestec.pl/?rest_route=/wp/v2/posts&categories=18

Dostajesz JSON zawierający 3 (może być 4 jak dodamy LITE) elementową listę z postami o każdym teamie
* Pole "title" -> Pole "rendered" -> tytuł opisujący team 
* Pole "excerpt" -> Pole "rendered" -> treść postu o teamie 

Przedstawienie Zarządu - ID = **19** - Post o zarządzie

Przedstawienie Osoby - ID = **20** - Posty o istekerach, może ich być więcej, po stronie frontu do ustalenia jak to wyświetlać 

Przedstawienie teamu lokalnego lub międzynarodowego - ID = **22** - Posty o teamach, może ich być więcej, po stronie frontu do ustalenia jak to wyświetlać 

Przedstawienie Komitetu - ID = **23** - Posty o komitetach, może ich być więcej, po stronie frontu do ustalenia jak wyświetlać

Informacje o możliwościach oraz sekcja 'O nas' - te sekcje też są statyczne więc najłatwiej zahardkodować 

Projekty - Wszystkie projekty będą miały kategorię 'projekt' o ID = **24** Na ten moment nie ma możliwości rozróżniania projektów

Sekcja dołącz od nas - statyczny content z prostym przełącznikiem -> oddelegowane do frontendu 

Aktualności - ID = **25** - zbiór wszystkich aktualności, sortowanie po dacie 

Blog Podróżniczy - ID = **27** - zbiór wszystkich postów z bloga podróżniczego, sortowanie po dacie 

Loga Partnerów - posty z obrazkiem do wyciągnięcia z kontentu posta, ID=**3** 

Odnośniki do Social Mediów - statyczny content, hardkodujemy

## Media - zdjęcia będą do pobierania po prefixie przy użyciu atrybutu search. Będzie potrzeba dogadać konkretne prefixy do rzeczy które będzie chciecie wrzucać. Generalnie request wygląda tak: https://dev.wp.eestec.pl/?rest_route=/wp/v2/media&search=cos








