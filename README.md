# QUIZ PŁ

Projekt aplikacji webowej Quiz (zagadnienie gramifikacji) w ramach przedmiotu Komunikacja Człowiek-Komputer na Politechnice Łódzkiej.

## Instalacja
Wymagane: MySQL Workbench v8.x + MySQL Server v8.x (localhost:3306).

### Przygotowanie bazy danych
1. Zainstaluj serwer i ustaw hasło dla konta root.
2. Dodaj użytkownika bazy (zdefiniowane w pliku /backend/db.js):
- login: kck
- hasło: l4ce+=f$I$Rc
3. W Workbench dodaj połączenie dla użytkownika kck.
4. Połącz się jako kck, otwórz plik database.sql i zaimportuj schemat do bazy.

### Instalacja środowiska
1. Zainstaluj Node.js oraz npm.

### Uruchomienie aplikacji
1. Otwórz cmd i przejdź do folderu głównego (tam gdzie plik /app.js).
2. Wywołaj komendę:
```npm install```
3. Uruchom aplikację komendą:
```node app.js```
4. Aplikacja działa pod adresem: localhost:3000
