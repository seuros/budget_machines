# Changelog

## [0.4.5](https://github.com/seuros/budget_machines/compare/budget_machines/v0.4.4...budget_machines/v0.4.5) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([7eef8c4](https://github.com/seuros/budget_machines/commit/7eef8c49f8cdd49dccad6476de694a072f3a4ff3))

## [0.4.4](https://github.com/seuros/budget_machines/compare/budget_machines/v0.4.3...budget_machines/v0.4.4) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([0e1ee89](https://github.com/seuros/budget_machines/commit/0e1ee8914a28c20d1edc4bd613a17f8e79033c4d))

## [0.4.3](https://github.com/seuros/budget_machines/compare/budget_machines/v0.4.2...budget_machines/v0.4.3) (2026-11-16)


### Bug Fixes

* deny runtime indexing in the budget core and use matryona registry! ([7144843](https://github.com/seuros/budget_machines/commit/71448431417b61e69606e791738ff7747cc90c57))

## [0.4.2](https://github.com/seuros/budget_machines/compare/budget_machines/v0.4.1...budget_machines/v0.4.2) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 and read standings and samples through names_only tables ([35a80c6](https://github.com/seuros/budget_machines/commit/35a80c6ff26785feacd96628ef4d17fb3654e634))

## [0.4.1](https://github.com/seuros/budget_machines/compare/budget_machines/v0.4.0...budget_machines/v0.4.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 and read standing with which ([44f508e](https://github.com/seuros/budget_machines/commit/44f508ed48730c5da31043002048b509a7cbfe73))

## [0.4.0](https://github.com/seuros/budget_machines/compare/budget_machines/v0.3.0...budget_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* build the binding on matryona-machines 0.2; read every value from the struct; compiler-checked state, change, policy and refusal symbols

### Features

* build the binding on matryona-machines 0.2; read every value from the struct; compiler-checked state, change, policy and refusal symbols ([9fbe6ac](https://github.com/seuros/budget_machines/commit/9fbe6ac909a740ad330633d27ad9128d41745449))

## [0.3.0](https://github.com/seuros/budget_machines/compare/budget_machines/v0.2.0...budget_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal and validate every value, private Account/Decision fields, derive Decision#measured?, clone-then-keep roll/evaluate

### Features

* seal and validate every value, private Account/Decision fields, derive Decision#measured?, clone-then-keep roll/evaluate ([8ccb894](https://github.com/seuros/budget_machines/commit/8ccb894896018e4b531361f5e2a1f321cf1a13cd))

## [0.2.0](https://github.com/seuros/budget_machines/compare/budget_machines/v0.1.2...budget_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. Ruby gains Objective, Counts, Rule, Windows, Verdict, Standing and Sample values; Monitor arguments are required; times are Integer nanoseconds.

### Features

* Refusal without alias, Duration evaluation instants, Ruby mirrors the core types ([0f2792d](https://github.com/seuros/budget_machines/commit/0f2792d88b01d6f7f331f1383aa5c779010f7a24))

## [0.1.2](https://github.com/seuros/budget_machines/compare/budget_machines/v0.1.1...budget_machines/v0.1.2) (2026-11-13)


### Features

* rename Refused to Refusal, keep deprecated alias ([cca679d](https://github.com/seuros/budget_machines/commit/cca679ddb53a8a45d626d141965cd255e45d6b7c))

## [0.1.1](https://github.com/seuros/budget_machines/compare/budget_machines-v0.1.0...budget_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([8a0d71a](https://github.com/seuros/budget_machines/commit/8a0d71a7a80ccb3c2fda733ed1aaf0623e88c4c5))
