<div align="center">

# Company Directory

An API-driven company directory developed as an Artsofte frontend technical assignment.

![Technical assignment](https://img.shields.io/badge/Technical_Assignment-121D2C?style=flat-square)
![Angular](https://img.shields.io/badge/Angular_20-121D2C?style=flat-square&logo=angular&logoColor=FF8BA7)
![TypeScript](https://img.shields.io/badge/TypeScript_5-121D2C?style=flat-square&logo=typescript&logoColor=78B5FF)
![Angular Material](https://img.shields.io/badge/Angular_Material-121D2C?style=flat-square&logo=angular&logoColor=D6A1E6)
![RxJS](https://img.shields.io/badge/RxJS-121D2C?style=flat-square&logo=reactivex&logoColor=FF8BA7)
![SCSS](https://img.shields.io/badge/SCSS-121D2C?style=flat-square&logo=sass&logoColor=F3A9D2)

[Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started)

</div>

## About the project

Company Directory is a frontend application for browsing companies returned by an external mock API. Users can request different pages, search for companies by name, apply industry and company-type filters, select a sort order and open individual company detail pages.

The project explores Angular's modern component APIs, Signals, Reactive Forms, dependency injection and Angular Material while keeping HTTP requests separate from presentation components.

## Features

| Feature | Implementation |
| --- | --- |
| Company listing | Reusable cards presenting a company's logo, name and suffix. |
| API-driven pagination | Angular Material paginator with 5, 10 or 15 records per page; the server's reported total is used for pagination. |
| Search and filtering | Name, industry and company type passed as query parameters to the external API. |
| Sorting | Name, type or industry, in ascending or descending order; implemented through API parameters. |
| Company details | Individual detail route with company logo, name, industry, catchphrase, phone and address. |
| Reactive UI state | Angular Signals store company results, page state, total count and available filter options. |
| Forms | Reusable Reactive Forms components for filter and sort controls. |
| Navigation | Shared header/footer layout, parameterized detail pages and a fallback 404 page. |

## Architecture

```mermaid
flowchart TD
    Form["Reactive Forms: search, filters, sorting"] --> List["CompanyList"]
    Paginator["Angular Material paginator"] --> List
    List --> Service["Company service / HttpClient"]
    Service <--> API["External company API"]
    Service --> Signals["Signals: results and total count"]
    Signals --> Cards["Company cards"]
    Cards --> Detail["Company detail route"]
    Detail --> Service
```

### Technical decisions

- **Signals:** the list stores result data, current page, page size, total count and filter options in signals. Cards and child form components use signal-based inputs, and the detail component uses a required input for its route ID.
- **Reactive Forms:** the parent list owns the filter and sort form groups and passes them down to dedicated form components.
- **API-driven state:** paging, search, filters and sorting are sent to the API instead of downloading and processing the entire company collection in the browser.
- **Dependency injection:** a company service encapsulates HTTP calls, a filter service derives unique filter options and a custom paginator service formats page labels.
- **Routing:** Angular Router provides a shared layout, list and detail routes. The routing configuration includes dynamic module imports and component input binding.
- **Typed responses:** TypeScript models describe company records, list requests and paginated responses.

## Project structure

```text
src/app/
├── app.config.ts               # Application providers and HTTP client
├── app.routes.ts               # Root routing
└── public/
    ├── company/
    │   ├── company-list/       # List orchestration and state
    │   ├── company-item/       # Reusable company card
    │   ├── company-detail/     # Individual company page
    │   ├── company-filter/     # Search and filter form
    │   ├── company-sort/       # Sort form
    │   └── company-routing-module.ts
    ├── components/             # Header, footer and 404 page
    ├── model/                  # Company and API types
    ├── services/
    │   ├── company.ts          # HTTP API integration
    │   ├── filter-service.ts   # Filter option derivation
    │   └── paginator-intl.ts   # Paginator label customization
    └── layout.ts               # Shared page layout
```

## Technology stack

| Technology | Purpose |
| --- | --- |
| Angular 20 | Components, routing, dependency injection |
| Angular Signals | Reactive list and detail state, component inputs |
| Angular Reactive Forms | Search, filtering and sorting controls |
| Angular Material / CDK | Paginator and Material styling |
| TypeScript 5.9 | Model and component typing |
| HttpClient / RxJS | HTTP requests and observable handling |
| SCSS | Component styling |
| Angular CLI | Development and application builds |

## API integration

The application uses a third-party mock company API configured in the company service:

```text
GET https://faker-api.milki.space/companies
GET https://faker-api.milki.space/companies/:id
```

The list request includes the following query parameters:

| Parameter | Purpose |
| --- | --- |
| `page` | One-based page number |
| `per_page` | Requested page size |
| `q` | Optional name search |
| `industry` | Optional industry filter |
| `company_type` | Optional company-type filter |
| `sort_by` | Sort field |
| `sort_order` | Ascending or descending order |

An example request generated by the service:

```text
/companies?page=1&per_page=5&sort_by=id&sort_order=asc
```

This is a frontend-only repository. The API is externally hosted and requires network access. Its live availability and behavior were not verified during the source review.

## Getting started

### Prerequisites

- Node.js compatible with Angular 20 (Node.js 24 was used for the build verification)
- npm
- Internet access for the external company API and fonts

```bash
git clone https://github.com/k1ngnes/artsofte-test.git
cd artsofte-test
npm ci
npm start
```

Open http://localhost:4200.

### Build

```bash
npm run build
```

The production output is generated under `dist/artsofte-test/`.

For a development build:

```bash
npm run build -- --configuration development
```

### Tests

The repository includes Jasmine/Karma spec files and an Angular CLI test command:

```bash
npm test
```

These specs are primarily starter smoke tests rather than a comprehensive behavioral suite. Their TypeScript compilation was verified; browser-based test execution was not performed.

## Verification

| Check | Result |
| --- | --- |
| Dependency installation | Passed (lifecycle scripts disabled) |
| Angular production build | Passed with an initial bundle budget warning |
| Angular development build | Passed |
| Test specification TypeScript compilation | Passed |
| Browser UI and external API | Not verified |
| Karma test execution | Not verified |

The production initial bundle measured 679.56 kB, above the configured 500 kB warning threshold but below the 1 MB error threshold.

## Limitations and future improvements

- Filter choices are derived from the first returned page, rather than a complete list of API filter values.
- Search, filter and sort changes issue new requests without explicitly resetting to the first page or cancelling older requests.
- Using `HttpParams` instead of manual URL concatenation would improve query encoding.
- API errors are currently logged; visible loading, empty and error states would improve the experience.
- The initial bundle could be reduced, and the starter test suite expanded to cover request parameters, pagination and form behavior.

---

Frontend technical assignment by [Daniel (k1ngnes)](https://github.com/k1ngnes).
