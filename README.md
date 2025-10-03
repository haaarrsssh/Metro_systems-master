## Metro Systems

A desktop application for managing a metro transit system, built in Java (Swing) with a MySQL backend. It supports administration of routes, stations, fares, smart cards, tokens, employees, and receipts, along with role-based access for admins and employees.

Author: Harsh Tyagi

### Features
- **User roles**: Admin and Employee logins
- **Metro management**: Create, fetch, and delete metro lines
- **Stations and routes**: Add stations and routes, search and manage
- **Fare management**: Add/update fares
- **Smart cards**: Create, search, recharge, and delete smart cards
- **Tokens**: Issue tokens and search token bookings
- **Employees**: Create and delete employees; change passwords
- **Receipts and billing**: Cash receipt generation

### Tech Stack
- **Language/Runtime**: Java (JDK 8+)
- **GUI**: Swing (NetBeans GUI builder forms: `.form` files)
- **Database**: MySQL
- **Build**: Ant (NetBeans project with `build.xml`)
- **Dependencies**:
  - `mysql-connector-java-5.1.23-bin.jar`
  - `jcalendar-1.4.jar`

### Repository Layout
- `metro_system/` – Java source code and NetBeans forms
- `dist/` – Built artifacts (executable JAR, `lib/` with dependencies, `metros.sql` dump)
- `build.xml` – Ant build script
- `Images/` – App images used in UI/screenshots

### Prerequisites
- Java JDK 8 or newer (`java -version`)
- MySQL Server (5.7+ recommended)
- NetBeans (optional, recommended for editing UI forms) or Ant CLI

### Database Setup
1. Create a MySQL database named `metros` (or your preferred name):
   ```sql
   CREATE DATABASE metros CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. Import the schema/data from the provided dump:
   - Using MySQL CLI:
     ```bash
     mysql -u root -p metros < dist/metros.sql
     ```
   - Or import via your preferred MySQL client.
3. If you use a different database name, user, or password, update the app configuration in `metro_system/convar.java`:
   ```java
   package metro_system;

   public interface convar {
       String path = "jdbc:mysql://localhost/"; // host and protocol
       String place = "metros";                 // database name
       String username = "root";                // db user
       String password = "";                    // db password
   }
   ```

### Build
You can build either from NetBeans or via Ant.

- NetBeans:
  - Open the project folder.
  - Clean and Build (NetBeans will generate `dist/metro_System.jar`).

- Ant (from project root):
  ```bash
  ant clean jar
  ```
  The output JAR and dependencies will be in `dist/`.

### Run
After building, run the packaged application:

```bash
java -jar dist/metro_System.jar
```

Notes:
- The `dist/lib/` folder contains required dependencies; the JAR manifest is configured to reference them.
- If you encounter `ClassNotFoundException` for MySQL or JCalendar, run from the `dist/` folder or ensure `dist/lib/` is alongside the JAR.

### First-time Use
- Launch the app and configure users:
  - Use the admin creation screen to register the first admin (menu option typically labeled “Create Admin”).
  - Then create employee accounts as needed.
- Set up routes, stations, and fares prior to issuing tokens and smart cards.

### Screenshots
Below are a few illustrative images from the application (more assets in `Images/`):

![Metro Wallpaper](Images/METRO%20Wallpapers.jpg)
![Card Book](metro_system/cardbook.png)
![Token Booked Search](metro_system/tokenbookedsearch.png)

### Troubleshooting
- **Cannot connect to database**: Verify MySQL is running, credentials in `metro_system/convar.java` are correct, and the `metros` database exists with imported schema.
- **GUI forms not opening in IDE**: Use NetBeans (the project includes `.form` files designed for the NetBeans GUI builder).
- **Ant build fails**: Ensure JDK 8+ is configured and `ANT_HOME`/Java paths are correct. You can also build from NetBeans.

### Development Notes
- The project uses NetBeans form editor; modify UI via `.form` files where possible.
- Keep third-party JARs under `dist/lib/` or your IDE’s library manager.

### License
No license has been specified. If you intend to use or distribute this project, please add an appropriate license.

### Credits
- Developed by Harsh Tyagi
