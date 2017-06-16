## Protokół aplikacyjny

Protokół typu zapytanie-odpowiedź wzorowany na protokole [POP](https://en.wikipedia.org/wiki/Post_Office_Protocol).
Do przesyłania danych wykorzystany został format [JSON](http://json.org).

### Przykładowe sesje TCP

Komunikaty klienta/serwera poprzedzone zostały literami C i S (nie są cześcią protokołu). Odpowiedzi serwera zawsze rozpoczynają się słowem "+OK" dla sygnalizacji sukcesu lub "-ERR" dla sygnalizacji błędu.

##### Pobieranie testu

_(Nawiązanie połączenia TCP)_  
S: `+OK Etestd 0.1`  
C: `USER jan`    
S: `+OK 64db0e09-f6f1-4c66-8def-db288aa61827` _(Uwierzytelnienie klienta a'la [CHAP](https://en.wikipedia.org/wiki/Challenge-Handshake_Authentication_Protocol))_  
C: `0ba54ba7d4c73b5c44bc8ca396a4e5a8`  
S: `+OK STUDENT Hello jan, how are you?` _(Poziom autoryzacji STUDENT)_  
C: `GET TESTS`  
S: `+OK`  
_(Serwer przesyła JSON z listą testów dostępnych dla użytkownika)_   
C: `GET TEST c10ae7c7-3b1d-48d7-b949-e0165b3f3822`  
S: `+OK`  
_(Serwer przesyła JSON z testem)_   
C: `BYE`  
S: `+OK Bye-bye jan, it was nice talking to you`  
_(Następuje zamknięcie połączenia TCP)_

##### Przesyłanie odpowiedzi

_(Nawiązanie połączenia TCP, uzyskanie poziomu autoryzacji STUDENT j.w.)_   
S: `+OK STUDENT Hello jan, is it you again?`  
C: `PUT ANSWERS`  
S: `+OK Allright, now send me your answers`  
_(Klient przesyła odpowiedzi w formacie JSON)_   
S: `+OK Got it!`  
C: `BYE`  
S: `+OK Bye-bye jan, it was nice talking to you`  
_(Następuje zamknięcie połączenia TCP)_