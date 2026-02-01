# QUIZ PŁ

Projekt aplikacji webowej Quiz (zagadnienie gramifikacji) w ramach przedmiotu Komunikacja Człowiek-Komputer na Politechnice Łódzkiej.

## Wymagania
- MySQL Server v8.x + MySQL Workbench v8.x (lokalnie na `localhost:3306`).  
- Node.js + npm.

## Konfiguracja bazy danych (MySQL)
1. Zainstaluj MySQL Server v8.x oraz MySQL Workbench v8.x.
2. Podczas instalacji MySQL ustaw hasło dla użytkownika `root` (będzie potrzebne do tworzenia użytkowników/uprawnień).
3. Utwórz użytkownika bazy zgodnego z konfiguracją w `/backend/db.js`:
   - login: `kck`
   - hasło: `l4ce+=f$I$Rc`
4. W MySQL Workbench dodaj połączenie (connection) dla użytkownika `kck`:
   - Host: `localhost`
   - Port: `3306`
5. Połącz się w Workbench jako `kck`, otwórz plik `database.sql` i zaimportuj schemat do bazy:
   - Workbench: **Server → Data Import** → wybierz plik/źródło → wybierz docelowy schemat (target schema) → **Start Import**. [web:2][web:1][web:8]

> Uwaga: te dane dostępowe są tylko do uruchomienia lokalnego. Do produkcji użyj własnych haseł i najlepiej przenieś je do `.env`.

## Instalacja zależności (Node.js)
W katalogu głównym repo (tam gdzie `app.js`) uruchom:
```bash
npm install
