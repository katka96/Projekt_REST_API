# Projekt: Testování REST API

## Obsah repozitáře
- `Testovani_REST_API.pdf` - finální dokumentace projektu
- `Testovani_REST_API.docx` - editovatelná verze dokumentace
- `Testovani_RESTAPI.json` - Postman collection
- `README.md` - stručný popis projektu

## Rozsah testování
- přihlášení přes `POST /login`
- GET, POST, PUT a DELETE pro `/students`
- kontrola dat v PostgreSQL přes DBeaver (`SELECT`, pouze čtení)
- pozitivní, negativní a validační scénáře
- ověření chybějícího a neplatného Bearer tokenu
- kontrola nalezených chyb BUG-01 až BUG-04

Dokumentace obsahuje testy 01 až 26. Postman collection obsahuje 25 API requestů. Test 22 je SQL kontrola v DBeaveru, proto nemá samostatný request v Postmanu.

## Nalezené chyby
- **BUG-01** - PUT s `isEuCitizen=true` uloží hodnotu `false`.
- **BUG-02** - DELETE vrátí úspěch, ale záznam zůstane dostupný přes API i v databázi.
- **BUG-03** - požadavek bez Bearer tokenu vrací `403 Forbidden` místo očekávaného `401 Unauthorized`.
- **BUG-04** - GET a DELETE neexistujícího ID vrací `500` místo očekávaného `404`.

## Spuštění
1. Importovat `Testovani_RESTAPI.postman_collection.json` do Postmanu.
2. V Collection variables doplnit `login` a `password`.
3. Spustit collection v Runneru.
4. Databázové kontroly provádět v DBeaveru pouze pomocí `SELECT`.

Přihlašovací údaje ani platný Bearer token nejsou v odevzdávaných souborech uložené.
