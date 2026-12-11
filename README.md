<div align="center">

# Ramiro Ortiz

**Backend developer** · .NET / C# · Go · Flutter

<p>
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white">
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white">
</p>

</div>

`EN` — Backend-leaning developer. What interests me in software is where the domain logic lives: invariants, edge cases, failure modes. Not which framework is fashionable this month.

`ES` — Desarrollador backend. Lo que me interesa del software es dónde vive la lógica de dominio: invariantes, casos borde, modos de falla. No qué framework está de moda este mes.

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

### [compilador](https://github.com/ramiroortizz/compilador) · Java · Bison · x86 assembly

A compiler for a small statically typed language, written for the Compilers and
Interpreters course: source in, x86 assembly out.

- **Bison grammar** (`Gramitica.y`) drives the parse, with every semantic rule
  implemented as its own Java class under `accionesSemanticas/`
- Symbol table, type checking and code generation split across `compilador/` and
  `utilidades/`
- Covers simple and multiple assignment, `PRINT`, `TRUNC`, `RETURN`, `IF`, `FOR`,
  functions and lambdas
- **Semantic diagnostics**, which is where the real work was: division by zero,
  precision loss when narrowing a float to an int, and recursion depth on function
  invocation
- Emits an actual `.asm` file — the generated output is checked in as `salida.asm`

Earlier I also wrote **CheCompiler** (Python, SLY + `llvmlite`): a compiler for a
Spanish-keyword language that lowers all the way to LLVM IR, with a semantic
checker of its own.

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

## Stack

**Backend:** C# · .NET / ASP.NET Core · EF Core · SQL Server · Go · Python
**Mobile:** Flutter · Dart
**Compilers:** Java · Bison / Yacc · LLVM IR · x86 assembly
**Data & tooling:** SQL · Docker · Git
**Working knowledge:** JavaScript · HTML/CSS · SQLite
**Going deeper into:** idempotency and concurrency · compiler internals ·
orbital mechanics

## Contact

[ramiroortiz556@gmail.com](mailto:ramiroortiz556@gmail.com)
