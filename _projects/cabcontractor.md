---
title: "CabContractor"
subtitle: "Construction project planning and tracking"
order: 4
date: 2026-10-08
collection: projects
tech: "FastAPI, PostgreSQL, SQLAlchemy, vanilla ES6 modules"
# The repository is private, so this link 404s for visitors.
# Uncomment it if you make the repo public.
# github: "https://github.com/jrourke48/CabContractor"
# thumbnail: /images/projects/cabcontractor.png
---

A web app for planning and tracking construction projects — ADUs, new builds,
remodels and subdivisions — on residential property.

It covers the whole arc of a deal: pull a property's data from RentCast or by
scraping Zillow/Redfin, model what could be built on it under the local zoning,
then track budget, expenses, permits and photos once the work starts.

## Architecture

```
public/                 Frontend — vanilla ES6 modules, no build step
   │  fetch() to the API
   ▼
backend/                FastAPI (Python)
   │
   ├── RentCast API     Property details, value and rent estimates
   ├── HomeHarvest      Zillow/Redfin scraping, cached 30 days
   └── PostgreSQL       Properties, projects, expenses, photos
```

The backend is organised around SQLAlchemy models describing a project type
hierarchy, Pydantic schemas for request and response validation, a services
layer holding the business logic and the RentCast/HomeHarvest clients, and two
domain modules that do the interesting work:

- **`zoning/`** — encodes the zoning standards for Ag and R1–R4 parcels
- **`analysis/`** — deal analysis: given a parcel, what could it become?

The frontend is deliberately build-step-free — plain ES6 modules with a small
service layer (API client, state manager, router, notifications) behind
dashboard, project detail, budget, calculator and calendar views.

## Notes

Tested with a pytest suite against the API. The repository also still carries a
small Express server that predates the Python API and now only serves the
frontend during development.
