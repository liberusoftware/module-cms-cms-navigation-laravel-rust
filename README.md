# CMS Navigation API — Laravel Rust

> Optional API presentation package for the Navigation capability. It exposes `/api/v1/cms/navigation` CRUD operations and nested item mutations, while all menu, link-type, hierarchy, visibility, and tenant invariants remain in the core `MenuService` boundary.

[Product reference](https://github.com/liberusoftware/project-cms-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the planned Rust module for the **[Liberu CMS](https://www.liberu.co.uk)** product. It is intended to provide a reusable Rust capability crate in the product workspace, with a clear public boundary that can be composed by the product host and reused without depending on host-specific implementation details.

## Planned capability scope

- Optional API presentation package for the Navigation capability. It exposes `/api/v1/cms/navigation` CRUD operations and nested item mutations, while all menu, link-type, hierarchy, visibility, and tenant invariants remain in the core `MenuService` boundary.

## Integration direction

- Keep domain rules, validation, and capability-specific persistence within this module.
- Expose explicit actions, queries, policies, and integration contracts for the host application.
- Keep tenant and actor context explicit across requests, jobs, and persistence operations.
- Add migrations, API routes, and web delivery only where this capability requires them.
- Keep optional API behavior aligned with Liberu's shared API contract and avoid coupling the module to a particular presentation layer.

## Repository status

This is a public module skeleton. It currently documents the intended capability boundary; implementation code, migrations, tests, and CI have not yet been added. The listed scope describes planned behavior, not shipped functionality.

## Related projects

- [Product application reference](https://github.com/liberusoftware/project-cms-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
