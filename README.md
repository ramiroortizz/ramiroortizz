# Ramiro Ortiz

Backend-leaning developer. I care about where the actual problem lives — the
domain logic — more than about which framework is fashionable this month.

Most recently: a full-stack loyalty platform in **.NET 10 + Flutter**, where the
real work was the business rules, idempotency and concurrency, not the CRUD.

---

## Featured projects

### [La Celeste](https://github.com/ramiroortizz/la-celeste) · C# / .NET 10 · SQL Server · Flutter

A loyalty program for a bakery: customers earn points on purchases, redeem them
for catalogue rewards, and receive coupons. HTTP API on the backend, Flutter app
on the client.

The interesting part isn't the persistence — it's the invariants:

- **.NET 10 / ASP.NET Core Minimal APIs**, split into `Api`, `Application` and
  `Domain` so no layer reaches past the one below it
- **EF Core 10 + SQL Server 2022** in Docker, JWT bearer auth, passwords hashed
  with PBKDF2-SHA256 at 210,000 iterations
- **Idempotent redemption** keyed per request: retrying the same redemption never
  deducts points twice
- Cancelling a redemption returns both the points *and* the stock
- **xUnit** suite built around the business rules
- **Flutter / Dart** client — login, balance, catalogue, redemption, history,
  coupons, Material 3

### [COSMOS](https://github.com/ramiroortizz/cosmos) · Go · SQLite · vanilla JS

An astronomy web app that answers one question: *what is worth looking at in the
sky tonight, from where I'm standing?* Enter a location, get the events worth
observing today, tomorrow, or over the next seven days.

- **Go REST API** split by concern — `cmd/server`, `internal/astronomy`,
  `internal/satellite`, `internal/repository`, `internal/services`
- **SQLite** for computed events and saved favourites
- **SGP4 orbital propagation** (`akhenakh/sgp4`) to derive real satellite passes
  from TLE data
- Frontend in plain HTML/CSS/JS — no framework standing between the data and the
  screen

## Other work

**[CheCompiler](https://github.com/gricciuto/CheCompiler)** · Python · university
final project, team

A full compiler for *Che*, an educational language with Spanish keywords. The
pipeline is hand-written: SLY lexer → SLY parser → typed AST → LLVM IR via
`llvmlite`, with a semantic checker that catches undeclared variables, type
mismatches, non-boolean conditions and division by zero. It emits real,
executable LLVM IR.

**[PracticoEspecialGrupo14](https://github.com/RamiroOrtiz02/PracticoEspecialGrupo14)**
· earlier coursework, kept on my previous account

## Stack

**Backend:** C# · .NET / ASP.NET Core · EF Core · SQL Server · Go · Python
**Mobile:** Flutter · Dart
**Data & tooling:** SQL · Docker · Git
**Working knowledge:** JavaScript · HTML/CSS · SQLite · LLVM IR
**Going deeper into:** idempotency and concurrency · orbital mechanics ·
compiler internals

## Contact

[ramiroortiz556@gmail.com](mailto:ramiroortiz556@gmail.com)
