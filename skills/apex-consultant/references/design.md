# Design decisions

## Choosing a component
| Need | Use |
|---|---|
| Users filter, save and download a report | Interactive Report |
| Edit many rows, master-detail lines | Interactive Grid |
| Fixed layout report, full HTML control | Classic Report / Template component |
| Single record | Form (native DML) |
| Menu / tiles | Cards or List |
| Long running work | Page process calling a package, or background execution / DBMS_SCHEDULER with status shown to the user |

## Pages and navigation
- Modal dialog for create/edit, normal page for work areas. A dialog page cannot be opened by a direct URL; that error is expected, not a bug.
- Pass keys through link items with checksum (Session State Protection), never build URLs by hand.
- Shared LOVs, shared authorization schemes, global page for common items. One place to change.
- Cascading LOV parents instead of Dynamic Action JavaScript.

## PL/SQL behind the pages
- One package per business area. Pages call procedures with parameters; no `v('P1_X')` deep inside packages.
- Validate in the package and raise a clear message; surface with `apex_error`.
- Never `insert into t values (...)` or `insert into log select * from t`: list columns. Adding a column otherwise breaks the code.
- Do not swallow exceptions (`when others then null`). Do not commit inside code a page process calls unless that is the design.
- Temporary "report scratch" tables need a session column (or a collection / global temporary table), otherwise users see each other's rows.

## Integrity and concurrency
- Constraints in the database; lost-update protection on forms and grids.
- Numbering with sequences, or a locked counter row when gaps are not allowed. Never `max(id)+1`.
- Money: NUMBER with explicit scale; round once, in one place.

## Multi-client products
- One code line; differences are settings in tables, default off, so old behaviour is unchanged until switched on.
- Versioned, repeatable change scripts per release, applied the same way to every client.
