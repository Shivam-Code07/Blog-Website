# Blog Website

A Django-powered blog website with posts, author profiles, tags, comments, and image support.

<!-- Optional: Add a screenshot here -->
<!-- ![Blog Website Screenshot](docs/screenshot.png) -->

## Features

- **Home page** showing the latest blog posts
- **All Posts** page with pagination
- **Post details** with comments
- **Author profiles**
- **Tag filtering** to browse posts by topic
- **Image support** for author profiles and post icons, cards, and hero images
- **Django Admin** for managing blog content
- **Comment validation and rate limiting**
- Custom 404 page

## Tech Stack

- Python
- Django
- SQLite for local development
- PostgreSQL support
- Pillow for image handling
- python-dotenv for environment variables

## Project Structure

```text
Blog-Website/
├── blogs/
│   ├── migrations/
│   ├── templates/
│   ├── static/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── tests.py
├── mywebsite/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── templates/
├── static/
├── manage.py
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Shivam-Code07/Blog-Website.git
cd Blog-Website
```

### 2. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv
.venv\\Scripts\\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the **project root**, beside `manage.py`.

```env
MYWEBSITE_SECRET_KEY=replace-with-a-long-random-secret
DJANGO_DEBUG=True
```

For production, set `DJANGO_DEBUG=False` and configure `DJANGO_ALLOWED_HOSTS` with your actual domain(s). Never commit your real `.env` file or secret key.

### 5. Run database migrations

```bash
python manage.py migrate
```

### 6. Create an admin account

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

The Django admin is available at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).

## Environment Variables

| Variable | Purpose |
|---|---|
| `MYWEBSITE_SECRET_KEY` | Django secret key; required |
| `DJANGO_DEBUG` | Enables or disables debug mode |
| `DJANGO_ALLOWED_HOSTS` | Hosts allowed when debug mode is disabled |
| `DATABASE_URL` | Optional database connection URL; SQLite is used by default |

Use environment variables for secrets and deployment-specific configuration. Do not add credentials or production secrets to this repository.

## Main Pages

| URL | Description |
|---|---|
| `/` | Home page with latest posts and tag filtering |
| `/all-posts/` | Paginated list of posts |
| `/authors/<author_id>/` | Author profile |
| `/all-posts/<post-slug>/` | Individual post |
| `/admin/` | Django administration |

## Images

The project supports images for author profiles and blog posts. Post images are organized into icon, card, and hero variants.

Uploaded media files are excluded from Git. Make sure your deployment environment is configured to store and serve uploaded media appropriately.

## Running Tests

Run the project tests with:

```bash
python manage.py test
```

## Security Notes

- Keep `.env` out of version control.
- Use a strong, unique `MYWEBSITE_SECRET_KEY`.
- Set `DJANGO_DEBUG=False` in production.
- Configure `DJANGO_ALLOWED_HOSTS` for your production domain.
- Use a production-ready database and configure static and media file handling before deployment.

## Contributing

Suggestions and improvements are welcome. For substantial changes, please open an issue or pull request first.

## License

No license has been specified for this repository yet.
