<div align="center">

# Jamester C. Mulato

**Flutter and full-stack engineer building civic, transport, and everyday software for the Philippines.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)

</div>

I build end-to-end products: the Flutter client, the API, the database, the
deployment, and the documentation that keeps them honest. My work tends to sit
where public information is hard to use, from tricycle fares to boarding-house
rent to emergency healthcare.

## Featured work

### FareFair — fare transparency for Cabadbaran City
A Flutter app, admin console, and PostgreSQL API that turn printed tricycle
ordinances into a searchable fare reference, record live trip evidence, and
explain an overcharge without inventing a price.

- [farefair-app](https://github.com/Jamester-Mulato/farefair-app) — Flutter app, offline map, fare assessment
- [farefair-backend](https://github.com/Jamester-Mulato/farefair-backend) — Express API, PostgreSQL schema, seed governance, AI ordinance reader

`Flutter` · `Express` · `PostgreSQL` · `Mapbox` · `OpenAPI` · `PGlite`

### Tahanan — boarding-house tenant and rent management
A Flutter app plus a TypeScript/Express API where owners manage rooms, tenants,
and rent, tenants see their own record, and administrators get a separate
security console.

- [tahanan](https://github.com/Jamester-Mulato/tahanan) — Flutter client, Express API, PostgreSQL, security controls and audit trail

`Flutter` · `TypeScript` · `Express` · `PostgreSQL` · `JWT` · `scrypt`

### EmergenC — verified healthcare facilities and civic assistance
A Flutter citizen app and LGU console backed by Supabase. The City Health
Office verifies and publishes facility records; citizens find care, navigate to
the entrance, and browse assistance programmes.

- [emergenc](https://github.com/Jamester-Mulato/emergenc) — Flutter app, Supabase schema/RLS, Edge Function, design system

`Flutter` · `Supabase` · `PostgreSQL` · `RLS` · `Mapbox`

## How I work

- **Offline-first where it matters.** Fare data, map tiles, and emergency
  guidance should still work on a bad connection.
- **The database is part of the product.** Constraints, RLS, append-only audit,
  and checksummed migrations, not just an ORM.
- **Evidence over guesses.** Fare amounts come from the printed document;
  overcharge findings come from recorded trip evidence; AI transcribes, it does
  not price.
- **Ship the docs with the code.** Setup, architecture, test evidence, and
  operations notes live next to the repository they describe.

## Toolbox

**Client:** Flutter, Dart, Material 3, provider, Mapbox
**Server:** Node.js, TypeScript, Express, Zod, OpenAPI
**Data:** PostgreSQL, Supabase, PGlite, SQL migrations
**Quality:** flutter analyze/test, Node test runner, GitHub Actions

## Currently

Looking for software engineering work where I can keep building products that
people use in the real world. The fastest way to see how I work is to open one
of the repositories above and follow its README.
