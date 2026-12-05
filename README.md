# Todo Manager – Spring Boot & Thymeleaf

Eine Web-Anwendung zur Verwaltung von Aufgaben (Todos) – mein erstes Spring-Boot-Projekt. Benutzer können sich registrieren, einloggen und ihre Todos anlegen und als erledigt markieren.

## Funktionen

- Registrierung und Login (Thymeleaf-Seiten `register.html` und `login.html`)
- Todos pro Benutzer anzeigen (`/todos-page`)
- Neue Todos anlegen und als erledigt markieren
- Datenhaltung mit Spring Data JPA in MySQL

## Technologien

- Java 17, Spring Boot 3.4
- Spring Web, Spring Data JPA, Thymeleaf
- MySQL
- Maven (Maven Wrapper enthalten)

## Projektstruktur

```
src/main/java/com/example/my_first_app
├── MyFirstAppApplication.java   Startklasse
├── StartPageController.java     Startseite
├── Todo.java / User.java        JPA-Entities
├── TodoRepository.java          Datenzugriff Todos
├── UserRepository.java          Datenzugriff Benutzer
├── TodoController.java          REST-Endpunkte für Todos
├── TodoPageController.java      Thymeleaf-Seiten für Todos
└── Usercontroller.java          Registrierung und Login
src/main/resources/templates     login.html, register.html, todos.html
```

## Starten

Voraussetzungen: Java 17+ und ein laufender MySQL-Server.

```bash
git clone https://github.com/Hossamobi92/todomanager.git
cd todomanager
```

Zugangsdaten für MySQL als Umgebungsvariablen setzen (die Datenbank `todoapp` wird automatisch angelegt):

```powershell
# Windows (PowerShell)
$env:DB_USERNAME="root"
$env:DB_PASSWORD="DEIN_PASSWORT"
.\mvnw.cmd spring-boot:run
```

```bash
# Linux / macOS
export DB_USERNAME=root
export DB_PASSWORD=DEIN_PASSWORT
./mvnw spring-boot:run
```

Danach im Browser http://localhost:8080 öffnen.

## Geplante Verbesserungen

- Passwörter mit BCrypt hashen und Login über Spring Security
- Todos nur für den eingeloggten Benutzer sichtbar machen (Session statt `userId` im Request)
- Todos bearbeiten und löschen
- Tests mit JUnit und MockMvc

## Autor

**Mohamed Hossam Obideen** – [GitHub](https://github.com/Hossamobi92)
