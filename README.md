# Neighbourhood Association Portal

A web portal built for a neighbourhood association in Tres Cantos, near Madrid, which uses it today. Neighbours can book the community room, borrow books, send proposals for the town council and ask for things the centre needs. The people who run the association review everything from one place.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs) ![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white) ![Django](https://img.shields.io/badge/Django%20REST-6-092E20?logo=django) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ready-4169E1?logo=postgresql&logoColor=white)

![Calendar of the community room, with the bookings of January and the agenda of the selected day](docs/images/calendar.png)

The interface is in Spanish, because it is made for the people of the association. The names and bookings in the screenshots are invented.

## What you can do

| Area | Neighbours | Administrators |
|---|---|---|
| **Room bookings** | Ask for a time slot, once or every week, month or quarter | Accept or reject each request |
| **Library** | Search the catalogue and ask for a book | Approve, hand over and receive books |
| **Council proposals** | Send a proposal and follow its progress | Record when it was presented and the answer |
| **Purchases** | Suggest something the centre needs | Approve, reject or mark it as bought |
| **Membership** | Fill in the form to join, or ask to leave | Keep the register of members and their fees |

| Library | Pending requests | On a phone |
|---|---|---|
| ![Library catalogue with a search box and loan buttons](docs/images/library.png) | ![List of requests with buttons to accept or reject them](docs/images/requests.png) | <img src="docs/images/mobile.png" alt="The library on a phone, with the menu at the bottom" width="220"> |

## How it is built

![Architecture: a Next.js interface talks to a Django REST API with five modules and a database](docs/architecture.svg)

- **Interface.** Next.js and React, exported as a static site, so it can be hosted almost anywhere.
- **API.** Django REST Framework, with one Django app per area: users, bookings, library, proposals and purchases.
- **Sessions.** JSON Web Tokens. Logging out cancels the refresh token on the server.
- **Database.** SQLite to work on your computer and PostgreSQL when it is deployed.

Some decisions we think are worth a look:

- **Rules live on the server.** Two bookings cannot overlap, and only an administrator can accept or reject one. The interface helps, but the API has the last word.
- **The database protects the library.** A constraint prevents a book from having two active loans, even if two requests arrive at the same moment.
- **Members cannot approve themselves.** Fields such as membership status, member number or paid fee are read-only in a member's own profile.

## My part

I worked on the interface. I split one very large page into separate pages and reusable components, with shared navigation and session handling, and adapted the design to phones, including the menu at the bottom of the screen.

## Run it

You need Python 3.12 or later and Node.js 20.9 or later.

**1. API**

```bash
git clone https://github.com/claudiaperezz/neighbourhood-association-portal.git
cd neighbourhood-association-portal/backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"
```

Copy the key that the last command prints into `SECRET_KEY`, in the `.env` file. Then:

```bash
python manage.py migrate
python manage.py createsuperuser                          # your administrator account
python manage.py importar_libros --usar-listado-validacion   # optional: 44 sample books
python manage.py runserver
```

**2. Interface**, in another terminal, from the root of the project:

```bash
cd frontend
npm ci
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. The documentation of the API is at `http://127.0.0.1:8000/api/docs/`.

## Tests

```bash
cd backend && python manage.py test
cd frontend && npm run lint && npm run build
```

There are 32 tests for the API. They cover overlapping and repeated bookings, permissions, loans, purchases, proposals and member numbers.

## Documents

- [API overview](docs/API_OVERVIEW.md)
- [What the project covers](docs/PROJECT_SCOPE.md)
- [How to deploy it](docs/DEPLOYMENT.md)
- [Security and privacy](SECURITY.md)

## Limits

- For a repeated booking, the server only checks the first date for clashes. The calendar warns about the rest, but the API does not block them yet.
- The member form asks for sensitive data, such as identity document and bank account. This repository contains no real data. Before using it with real people, read the [security notes](SECURITY.md).

## About

Team project of the Service-Learning programme (Aprendizaje y Servicio), in the degree in Mathematical Engineering and Artificial Intelligence at Comillas ICAI. See [`CONTRIBUTORS.md`](CONTRIBUTORS.md).

The code has no open-source licence, so please ask the team before reusing it.
