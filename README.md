# 📸 InstaPy

A small photo-sharing social network built with **Django**. Users sign up, post photos (cropped to a square right in the browser), like, comment and follow each other.

The project started in my last year of high school as a first approach to Django, and was later rewritten from scratch following the framework's conventions: custom user model, separate apps, forms and class-based views, automated tests and configuration through environment variables.

> The app's interface is in Italian.

| Home | Profile | Post |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Profile](docs/screenshots/profile.png) | ![Post](docs/screenshots/post-modal.png) |

| Activity (feed) | Search | Settings |
|---|---|---|
| ![Feed](docs/screenshots/feed.png) | ![Search](docs/screenshots/search.png) | ![Settings](docs/screenshots/settings.png) |

## Tech stack

- **Backend:** Python 3.10+, Django 5.2 (LTS), SQLite
- **Images:** Pillow (upload validation and handling)
- **Frontend:** Django templates, Bootstrap 5, Bootstrap Icons, dependency-free JavaScript (`fetch`) and [Cropper.js](https://github.com/fengyuanchen/cropperjs) for cropping

## Features

- Sign up, login and logout with Django's authentication system (including password validation)
- Profile with photo, bio, post/follower/following counters and a "verified" badge
- Post photos with square cropping, edit captions, delete posts
- Likes and comments without page reloads; the post author can moderate comments
- Follow/unfollow, a feed with posts from people you follow, a **Discover** page with other users' posts, search by nickname
- Profile editing and account deletion (with password confirmation)
- Pagination for feed, Discover, profiles and search
- Django admin panel configured for every model

## How it's built

### Models

| Model | App | Description |
|---|---|---|
| `User` | accounts | `AbstractUser` with bio, birth date, gender, profile picture and a `verified` flag; the nickname is the `username` (always lowercase) |
| `Follow` | accounts | follower → followed relationship, unique and with no self-follow |
| `Post` | posts | photo, caption, date, author |
| `Like` | posts | one like per user per post |
| `Comment` | posts | a user's comment on a post |

### Main pages

| URL | What it does |
|---|---|
| `/` | home page for visitors (logged-in users are sent to the feed) |
| `/accounts/signup/`, `/accounts/login/` | sign up and log in |
| `/feed/` | posts from the people you follow |
| `/discover/` | latest posts from other users |
| `/search/?q=...` | search for a profile |
| `/u/<nickname>/` | a user's profile and photos |
| `/posts/new/`, `/posts/manage/` | create, edit and delete your posts |
| `/accounts/settings/` | edit your profile and delete your account |

Likes, comments and follows are `POST` endpoints that respond with JSON (`/posts/<id>/like/`, `/posts/<id>/comments/`, `/u/<nickname>/follow/`) and are called from `static/js/social.js`.

### Technical choices

- **Standard authentication:** `AbstractUser`, `LoginRequiredMixin`, logout via POST, Django's password validators.
- **Permissions:** only the author can edit or delete a post; a comment can be deleted by its author or by the post's owner.
- **Efficient queries:** likes and comments are counted in the database (`annotate`, `Exists`) and comments are loaded with `prefetch_related`; a test checks that the number of queries doesn't grow with the number of posts.
- **Security:** `SECRET_KEY` and hosts from environment variables, CSRF protection on every request, server-side checks for unique nicknames/emails, images validated with Pillow and a 5 MB size limit.

## Quick start

Requires Python 3.10+.

```bash
git clone https://github.com/RossiGiova/instapy.git
cd instapy

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # Windows: copy .env.example .env
python manage.py migrate         # creates the database (required the first time)
python manage.py seed_demo       # optional: sample profiles and photos
python manage.py runserver
```

Open <http://127.0.0.1:8000>. To create an admin account: `python manage.py createsuperuser`.

### Demo data

`seed_demo` creates 7 made-up profiles (`giulia.trek`, `marco.skyline`, `sofia.incucina`, `luca.surf`, `elena.astro`, `tommaso.design`, `nora.garden`) with 3–4 photos each, plus comments, likes and follows. The password is `demo-pass-123` for all of them. The photos are illustrations generated on the fly with Pillow, so no downloads are needed. Run `python manage.py seed_demo --reset` to recreate everything from scratch.

## Tests

```bash
python manage.py test
```

The tests cover sign up and login, permissions, likes, comments, follows, the feed, a constant number of queries and the `seed_demo` command.

## Project structure

```
config/      settings (base / dev / prod / test), root URLs, wsgi/asgi
accounts/    custom User, Follow, authentication, profile, search
posts/       Post, Like, Comment, feed, Discover, post management
core/        home page, shared forms and validators, demo data and the seed_demo command
templates/   base.html, per-app templates and reusable partials
static/      css, js (social.js, cropper-upload.js) and images
docs/        screenshots used in this README
```

## Configuration

Everything sensitive comes from the environment (see `.env.example`):

| Variable | Meaning |
|---|---|
| `DJANGO_SECRET_KEY` | required in production |
| `DJANGO_DEBUG` | `True`/`False` (defaults to `True` in development, `False` in production) |
| `DJANGO_ALLOWED_HOSTS` | comma-separated hosts |

`manage.py` uses `config.settings.dev` (and `config.settings.test` for tests); `wsgi.py` and `asgi.py` use `config.settings.prod`. In production you also need a web server for `/static/` and `/media/` (`collectstatic` writes to `staticfiles/`).

## What changed since the first version

- **Authentication:** a user model based on `AbstractUser` instead of hand-made password and session handling.
- **Security:** ownership checks on edit/delete, server-side validation, secret key out of the code.
- **Structure:** separate apps, URLs with `app_name`, one view per action instead of a single POST with a `type` field, `ModelForm` and class-based views, `base.html` with template inheritance.
- **Performance:** no more N+1 queries or `order_by("?")`, pagination.
- **Frontend:** a single `social.js`, a single cropping script, jQuery removed.
- **Repository:** `.gitignore`, `requirements.txt`, tests, migrations restarted from scratch, generated demo data instead of the database and personal photos.
