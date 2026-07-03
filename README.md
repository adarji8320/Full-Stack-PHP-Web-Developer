# Full-Stack PHP Web Developer

A small portfolio project showing the same landscape-photo-gallery page built two ways: a static **Front-End** demo and a dynamic **Back-End** demo backed by a PHP REST API and MySQL database.

## Preview

| Front-End | Back-End |
|---|---|
| ![Front-End screenshot](Front-End/screenshot-Front-End.png) | ![Back-End screenshot](Back-End/screenshot-Back-End.png) |

## Project Structure

```
Front-End/              Static HTML/CSS/JS version
  index.html             Page markup (populated via JS at runtime)
  js/jsonData.js          jQuery AJAX call that loads landscapes.json and renders the DOM
  js/landscapes.json       Sample profile + album data
  js/gradient.js           Animated background gradient
  css/style.css            Page styling

Back-End/                PHP + MySQL version
  index.php               Server-rendered page; calls the API and loops over the JSON result
  functions.php            Builds the API URL used by index.php
  api/
    album/read.php          REST endpoint: GET ?user_id=<id> -> JSON profile + albums
    objects/album.php        Album model (PDO)
    objects/user.php         User model (PDO)
    config/database.php      DB connection (PDO, MySQL)
    config/core.php          Error reporting setup
  database/landscapes.sql   Schema + seed data (tbl_user, tbl_album)
  js/gradient.js            Same animated gradient as Front-End
  css/style.css             Page styling
```

## Front-End

Plain HTML + jQuery, no build step or framework.

1. Open `Front-End/index.html` through a local server (not `file://` — the AJAX call to `landscapes.json` requires HTTP).
2. `jsonData.js` fetches `js/landscapes.json` and injects the profile info and photo cards into the page.

## Back-End

PHP + MySQL REST API consumed server-side.

### Prerequisites

- A local PHP server stack (XAMPP, WAMP, or `php -S`)
- MySQL/MariaDB

### Setup

1. Create a database named `landscapes`.
2. Import `Back-End/database/landscapes.sql` into it.
3. Confirm the credentials in `Back-End/api/config/database.php` match your local setup (defaults: host `localhost`, user `root`, empty password).
4. Serve the `Back-End/` folder and open `index.php`.

### API

`GET /api/album/read.php?user_id=<id>`

Returns the user's profile plus their photo albums as JSON:

```json
{
  "name": "Nick Reynolds",
  "phone": "555-555-5555",
  "email": "nick.reynolds@domain.co",
  "bio": "...",
  "profile_picture": "img/profile.jpeg",
  "album": [
    { "id": 1, "title": "...", "description": "...", "img": "...", "date": "2015-05-01", "featured": true }
  ]
}
```

If no user or no albums are found, it returns `{ "error_name": "user" | "album", "message": "..." }` instead.

Sample data ships with 2 users and 6 albums (`user_id=1` has albums; `user_id=2` has none; `user_id=3` doesn't exist) — useful for exercising all three response states.

## Known Limitations

- `Album::read()` and `User::read()` concatenate `$user_id` directly into the SQL string instead of using a bound parameter — this is a SQL-injection risk if ever exposed beyond local demo use.
- DB credentials are hardcoded for local development only.
- No dependency manifest, tests, or `.gitignore` — this is a learning/demo repo, not a production app.

## Author

**Akash Darji**
