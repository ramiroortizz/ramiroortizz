# Ramiro Ortiz

Backend-leaning developer. I care about where the actual problem lives — the
domain logic — more than about which framework is fashionable this month.

Right now I'm building **COSMOS**, an astronomy web app in Go that answers one
question: *what is worth looking at in the sky tonight, from where I'm standing?*

---

## Featured project

### [COSMOS](https://github.com/ramiroortizz/cosmos) · Go · SQLite · vanilla JS

Enter a location and get the astronomical events actually worth observing: sun
and moon rise/set, visible planets, ISS passes, meteor showers, conjunctions —
for today, tomorrow, or the next seven days.

What's inside:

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

**Comfortable:** Go · Python · SQL · Git
**Working knowledge:** JavaScript · HTML/CSS · SQLite · LLVM IR
**Going deeper into:** backend architecture · orbital mechanics · compiler internals

## Contact

[ramiroortiz556@gmail.com](mailto:ramiroortiz556@gmail.com)
