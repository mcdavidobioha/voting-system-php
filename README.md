# VoteNG — PHP Voting System

<p align="center">
  <img src="docs/banner.png" alt="VoteNG — online voting with voter, contestant and admin portals" width="100%">
</p>

<h3 align="center">A three-portal online voting system: voters cast ballots, contestants campaign, returning officers run the election.</h3>

<p align="center">
  <img alt="PHP 7.3" src="https://img.shields.io/badge/PHP-7.3-777BB4?logo=php&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-MariaDB%2010.1-4479A1?logo=mysql&logoColor=white">
  <img alt="Bootstrap 4" src="https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white">
  <img alt="jQuery" src="https://img.shields.io/badge/jQuery-3.2-0769AD?logo=jquery&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-legacy%20demo-f59e0b">
</p>

> **Status: 2020 learning project, not production software.** The database dump dates from November 2020, the code targets PHP 7.3 / MariaDB 10.1, and it predates prepared statements. Read [Security notes](#security-notes) before deploying anywhere.

## What it is

VoteNG is a PHP/MySQL voting portal with three independent front ends:

| Portal | Who | What they do |
| --- | --- | --- |
| Voter | Registered voters | Complete a profile (state → LGA → ward), pick an election category, cast one vote per category, review results |
| Contestant | Candidates | Register with a party, complete a profile, register for a contest with a poster and message, wait for approval |
| Admin | Returning officers | Approve contestants, manage parties/categories/news, start and stop elections, audit votes and logins |

## How it works

```mermaid
flowchart TD
  R[Visitor] -->|register.php| V[Voter account]
  V -->|complete profile| P[State / LGA / Ward]
  P -->|vote.php| C[Pick election category]
  C -->|vote-booth.php| S[Pick contestant]
  S -->|vote-details.php| VOTE[(votes table)]
  VOTE -->|one row per voter + category| D[Dashboard / results]

  CT[Contestant] -->|register.php| T[contestant_tmp]
  T -->|admin approval| A[contestant]
  A -->|contest.php| CR[contestreg]

  AD[Admin] -->|election.php| ON{Start / stop election}
  ON -->|active| C
  AD -->|votes.php| VOTE
```

Each role keeps its own session key (`vtlogin`, `ctlogin`, `adlogin`) and its own page tree under `app/`.

## Features

- Voter registration, login and a profile flow with cascading **state → LGA → ward** selects (37 states, 774 LGAs, 26 wards seeded)
- Multi-category elections with an admin **start/stop** switch
- Contestant registration, party assignment and an approval queue (`contestant_tmp` → `contestant`)
- One-vote-per-category enforcement per voter
- Vote audit data: voter id, voter IP, contestant, category, timestamp
- Admin dashboards with counts; party, category, contestant, voter and news management
- Login audit table (`userlog`) and a small news/blog section
- PHPMailer contact form

## Stack

| Layer | Choice |
| --- | --- |
| Backend | PHP 7.3, procedural `mysqli`, Apache + `.htaccess` |
| Database | MySQL / MariaDB 10.1 (`sql/db-schema.sql`) |
| Frontend | Bootstrap 4, jQuery 3.2, Font Awesome, DataTables, Select2, FilePond |
| Mail | PHPMailer (vendored) |

## Getting started

**Requirements:** PHP 7.x with `mysqli` and file uploads, MySQL/MariaDB, Apache (XAMPP/WAMP is the intended setup).

1. **Create the database and import the dump**

   ```bash
   mysql -u root -p -e "CREATE DATABASE vote_ng CHARACTER SET utf8mb4;"
   mysql -u root -p vote_ng < sql/db-schema.sql
   ```

   The dump was exported from a database named `elect-1`; the app config points at a different name. Use whichever name you create and set it in the config below.

2. **Point the app at your database** — edit `library/config/dbconn.php`:

   ```php
   define('DB_SERVER', '127.0.0.1');
   define('DB_USER',   'root');
   define('DB_PASS',   '');
   define('DB_NAME',   'vote_ng');
   ```

3. **Set site constants** — `library/config/constants.php` (site name, URLs, upload paths).

4. **Serve the folder** through Apache, e.g. copy it to `htdocs/vote-ng` and open `http://localhost/vote-ng/`.

5. **Make uploads writable** — `library/assets/app/uploads/` must exist and be writable by the web server.

6. **Sign in** with the seeded admin account from `sql/db-schema.sql` (`manager` table) and change its password immediately. Demo voter and contestant accounts can be created through the public registration pages.

## Database

`sql/db-schema.sql` creates:

| Table | Purpose |
| --- | --- |
| `voters` | Voter accounts and profile (state/LGA/ward, photo) |
| `contestant` / `contestant_tmp` | Approved and pending candidates |
| `parties` | Parties with logos and status |
| `contestcat` | Election categories |
| `contestreg` | Contest registrations (poster, message, approval) |
| `votes` | One row per voter per category, with IP and signature |
| `manager` | Admin/returning-officer accounts |
| `news` | News posts |
| `userlog` | Login/logout audit trail |
| `states`, `lga`, `wards` | Location reference data |

## Security notes

This codebase is a period piece and should be treated as such:

- **Passwords are MD5-hashed** (one seed account is `md5("admin")`). Migrate to `password_hash()` before any real use.
- **Queries interpolate request data directly** into `mysqli_query` across login, registration, voting and admin pages — SQL injection is possible on nearly every form.
- **No CSRF tokens**, no `session_regenerate_id()`, permissive session lifetimes.
- **File uploads are unrestricted** and land in a web-served directory.
- **Database credentials are committed** in `library/config/dbconn.php`. They are in the git history — rotate them if that host is still in use.
- The vote route trusts the posted `contestantid`/`catid`; only duplicate voting per category is checked.

If you want to use this as a starting point, rewrite the data layer with PDO prepared statements, replace MD5, add CSRF tokens and move configuration into environment variables first.

## Known limitations

- Targets PHP 7.3; expect deprecation warnings or breakage on PHP 8.x.
- Some asset and redirect paths assume the app is served from the web root.
- `forgot-password.php` references a table that does not exist in the schema.
- `app/contestant/result.php` and `app/voter/test.php` are empty placeholders.

## License

No license is declared. The code is published for reference and learning.
