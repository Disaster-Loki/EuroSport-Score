# EuroSport-Score

A PHP and MariaDB/MySQL web platform and REST API for tracking European football tournament schedules, match results, group standings, national teams, stadiums, players, and disciplinary cards.

## Description

**EuroSport-Score** combines a relational database schema (`EuroSportScore.sql`), an object-oriented PHP backend (`api/model/` and `api/controller/`), and frontend views (`resources/views/`) to manage and present live tournament statistics.

### Key Features

- **RESTful PHP API (`api/controller/`)**:
  - `CalendarController` — Match fixtures and schedules.
  - `GameDetailsController` & `GameResultController` — Match statistics and final scores.
  - `GroupTableController` — Group standings and points tables.
  - `NationalTeamController` & `PlayerController` — Team rosters and player profiles.
  - `CardController` — Yellow/red card tracking.
  - `StadiumController` & `CityController` — Host venues and cities.
- **Database Schema (`EuroSportScore.sql`)**: MariaDB/MySQL relational dump with foreign-key constraints across `Calendar`, `Stadium`, `Team`, `Player`, `GroupTable`, `Card`, and more.
- **Frontend Views (`resources/views/`)**: Login, signup, player profile, and match transmission views styled with custom CSS (`resources/css/`).

## Prerequisites

- **PHP 8.0+** (with `pdo_mysql` extension enabled)
- **MariaDB 10.x** or **MySQL 8.x**
- **Apache** (with `mod_rewrite`) or **Nginx + PHP-FPM**

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Disaster-Loki/EuroSport-Score.git
   cd EuroSport-Score
   ```

2. **Import the database schema:**
   ```bash
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS EuroSportScore;"
   mysql -u root -p EuroSportScore < EuroSportScore.sql
   ```

3. **Configure database credentials:**
   Edit `api/config/connection.php` if your MySQL host, port, username, or password differs from the local defaults (`localhost:3306`, user `root`, empty password).

4. **Serve the application:**
   Place the project in your Apache/XAMPP/LAMP web root (e.g. `/var/www/html/EuroSport-Score`) or start PHP's built-in development server:
   ```bash
   php -S localhost:8000
   ```

## Project Structure

- `EuroSportScore.sql` — MariaDB relational database schema and seed data.
- `api/config/connection.php` — PDO database connection setup.
- `api/model/` — Domain models (`Calendar`, `Card`, `City`, `GameDetails`, `GameResult`, `GroupParticipation`, `GroupTable`, `NationalTeam`, `OrganizerCountry`, `Player`, `Stadium`).
- `api/controller/` — JSON HTTP controllers for each entity.
- `resources/views/` & `resources/css/` — Web interface templates and stylesheets.
