# ROADMAP — factory-gate

Demo „brána továrny“: invariant harness + gate nad agentní smyčkou (implementer/test author), Go.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: rozestavěné (STOP H3, čeká na Olina)
- Poslední commit 2026-11-24

## Zbývá

- [ ] Olin spustí `make demo` a `make demo-live` end to end (live demo ještě neběželo), potvrdí BUILD_LOG (`PROGRESS.md` „Open questions“)
- [ ] Fáze 5 (gitleaks, govulncheck nenainstalované) a fáze 6 (test author na SPARKu) nezačaty; 7 gate evals: 9 OK, 2 známé miss (`PROGRESS.md`, `evals/RESULTS.md`)

## Poznámky

- Žádný živý běh nedošel k PASS (qwen3-coder padá na idempotenci) (`PROGRESS.md`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
