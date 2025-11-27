# prj_school-library
Testprojekt für eine Schulbibliothek

## Beschreibung
Eine Spring Boot Anwendung für eine Schulbibliothek mit REST API und JPA für die Datenbankanbindung.

## Technologien
- Java 21
- Spring Boot 3.2.5
- Spring Data JPA
- Spring Web (REST)
- H2 Database (In-Memory)

## Build und Start

### Voraussetzungen
- JDK 21
- Maven 3.x

### Bauen
```bash
mvn clean package
```

### Starten
```bash
mvn spring-boot:run
```

Die Anwendung startet auf Port 8080.

## REST API Endpoints

### Books

| Methode | Endpoint | Beschreibung |
|---------|----------|--------------|
| GET | `/api/books` | Alle Bücher abrufen |
| GET | `/api/books/{id}` | Ein Buch nach ID abrufen |
| POST | `/api/books` | Ein neues Buch erstellen |
| PUT | `/api/books/{id}` | Ein Buch aktualisieren |
| DELETE | `/api/books/{id}` | Ein Buch löschen |
| GET | `/api/books/search?title={title}` | Bücher nach Titel suchen |

### Beispiel: Buch erstellen
```bash
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Java Programming","author":"John Doe","isbn":"978-0134685991","year":2023}'
```

## H2 Console
Die H2 Database Console ist verfügbar unter: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:schooldb`
- Username: `sa`
- Password: (leer)
