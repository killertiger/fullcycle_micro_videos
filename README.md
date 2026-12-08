# Micro Videos (Python)

Admin API for a video catalog, built during the [Full Cycle](https://fullcycle.com.br/) course. It is a Django REST Framework service structured with DDD and Clean Architecture: the domain and use cases live in `src/core`, isolated from the Django infrastructure.

## Features

- **Categories**: create, list, get, update and delete (`/categories/`, `/categories/<id>/`).
  - Listing supports pagination (`page`, `per_page`), sorting (`sort`, `sort_dir`) and filtering by name (`filter`).
- **Cast members** (director or actor): entity, use cases, Django model/migration, repository and API resource are implemented, with filtering by `name` and `cast_member_type`. The routes (`/cast-members/`) are not yet registered in `src/django_app/urls.py`.
- Validation errors return `422`, missing resources return `404` (custom DRF exception handler).
- Middleware that parses complex query params such as `filter[name]=movie`.
- Environment-based configuration with Pydantic Settings (`envs/.env` + `envs/.env.<APP_ENV>`).
- Unit, integration and e2e tests with a custom pytest plugin (`--env` and `--group` options).

## Stack

Python 3.11, Django 4.2, Django REST Framework, dependency-injector, Pydantic / pydantic-settings, dj-database-url, MySQL 8 / SQLite, pytest (pytest-django, pytest-cov, model-bakery, Faker), PDM, Docker Compose and Dev Containers.

## Project structure

```
src/
├── core/
│   ├── __seedwork/   # shared base classes: entities, value objects, repositories, validators, DRF helpers
│   ├── category/     # Category bounded context (domain, application, infra, tests)
│   └── cast_member/  # CastMember bounded context
└── django_app/       # Django project: settings, urls, DI container, config
envs/                 # environment file examples
```

## Environment variables

Settings are read from `envs/.env` and then `envs/.env.<APP_ENV>`. Copy the examples and adjust them:

```bash
cp envs/.env.example envs/.env
cp envs/.env.test.example envs/.env.test
cp envs/.env.e2e.example envs/.env.e2e
```

| Variable | Description |
| --- | --- |
| `APP_ENV` | Selects the extra env file `envs/.env.<APP_ENV>` (tests default to `test`) |
| `DATABASE_DSN` | Database URL, e.g. `sqlite:///db.sqlite3` or `mysql://<user>:<password>@<host>:3306/<database>` |
| `DEBUG` | Django debug mode (`true`/`false`) |
| `LANGUAGE_CODE` | Django language code, e.g. `en-us` |
| `SECRET_KEY` | Django secret key: `<your-secret-key>` |
| `INSTALLED_APPS` | JSON list of Django apps (see `envs/.env.example`) |
| `MIDDLEWARES_ADDITIONAL` | JSON list of extra middlewares, e.g. `[]` |
| `TEST_KEEP_DB` | Reuse the test database between runs |
| `TEST_USE_MIGRATIONS` | Run migrations when creating the test database |

## Running the project

1. (Optional) Copy the compose override, which is required by the Dev Container:

   ```bash
   cp docker-compose.override.yaml.example docker-compose.override.yaml
   ```

2. Create the env files (see [Environment variables](#environment-variables)).
3. Start the containers. The `dev` profile also starts the MySQL `db` service; dependencies are installed by `pdm install` on startup:

   ```bash
   docker compose --profile dev up -d
   docker compose exec app bash
   ```

4. Apply the migrations and start the dev server at <http://localhost:8000>:

   ```bash
   pdm run manage migrate
   pdm run runserver
   ```

Example requests are available in [`api.http`](api.http) (VS Code REST Client).

## Tests

```bash
pdm run test            # all tests
pdm run test_cov        # with coverage (fails under 80%)
pdm run test_cov_html   # HTML coverage report in ./__coverage
pdm run test_e2e        # only tests marked with the e2e group
pdm run test_e2e --env=e2e   # same, using envs/.env.e2e (MySQL db_test service)
```

Run a specific test with the e2e env:

```bash
APP_ENV=e2e pytest src/core/category/tests/e2e/categories/test_e2e_post.py
# or
pytest -s --env=e2e src/core/category/tests/e2e/categories/test_e2e_post.py
```

Access the test database:

```bash
docker compose exec db_test bash
mysql -uroot -p   # password defined in docker-compose.yaml
```

```sql
SHOW DATABASES;
```

## Code quality

```bash
pdm run pep8     # apply autopep8 to ./src
pdm run pylint   # show pylint recommendations
```

## Libraries

- [Colorama](https://pypi.org/project/colorama/): colored output in the pytest plugin.
