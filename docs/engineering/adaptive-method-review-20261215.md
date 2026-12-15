# Adaptive engineering and evaluation review — fazenda-inteligente-cbr

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README.md: educational Phaser/Vite/TypeScript farming game integrating case-based reasoning into play.

## Method selection and rationale
Use game design iteration and human playtesting for experience; domain modeling and example-based/property tests for cultivation economy, case retrieval and persistence. Evaluate CBR with unseen cases, explicit ground truth and comparison to simple retrieval/rule baseline; not fixed matching of one authored scenario.

## Candidate qualification scenarios
Vary equivalent crop state and cases: nearest relevant case should be explainable, ties/unknowns handled according to spec; unrelated case must not be recommended solely because of shared words. Test sale/purchase conservation, save/reload, keyboard/navigation and real play session. Record actual educational learning objective separately from gameplay and CBR performance.

## Boundaries and next evidence
Do not overengineer course project, rewrite art or require a model provider. Preserve attribution, assets and historical demonstration.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://scikit-learn.org/stable/common_pitfalls
- https://agilealliance.org/glossary/atdd/

## Worked CBR experiment (NOT_RUN)

Inspect actual Phaser/TypeScript CBR data and scoring before deciding if a change is needed. Invented development corpus: cases with different crop condition, soil and objective, with labels reviewed before retrieval. A held-out case similar in relevant attributes but paraphrased must not be rejected for missing a literal word; an unrelated case with matching terminology must not automatically win. Preserve documented tie/unknown handling rather than inventing one. Compare current CBR with simple rule/nearest baseline on identical cases, then fresh cases withheld from calibration; measure relevance, explanation fidelity and coverage/abstention separately from player enjoyment. Verify economy/save-reload independently with native tests on actual rules. Record corpus version, case selection, outcome rationale and real playtest task feedback, if available. Avoid forcing an ML framework or hardcoded crop winners. [Leakage guidance](https://scikit-learn.org/stable/common_pitfalls.html).

### Auditoria de recuperação, adaptação e aprendizagem CBR (2026-12-15)

Baseline `370676e3036001d16256c539efdba4fe2002ee69`, 70 blobs. [src/systems/CBRSystem.ts](https://github.com/Soturine/fazenda-inteligente-cbr/blob/370676e3036001d16256c539efdba4fe2002ee69/src/systems/CBRSystem.ts) combina casos aprendidos e iniciais, similaridade ponderada, desempate por prioridade de resultado, regras de adaptação por estágio/cultura/solo/pragas, normalização de cultura ausente e explicação. Isso distingue recuperação de adaptação; não se trata de modelo estatístico qualificado por si só.

**Hipótese:** pesos e regras podem funcionar no cenário inicial e generalizar mal para combinações inéditas. Não ajustar por memorizar os mesmos casos nem exigir recomendação textual idêntica. Preservar regras válidas do jogo; separar casos de teste para pesos, empate, normalização, persistência e adaptação. Controle: solo encharcado com ação recuperada regar; avaliar se a adaptação impede recomendação incompatível conforme regra existente; duas recomendações igualmente válidas podem passar se preservarem restrições. Testar aprendizagem desligada/ligada em partida sintética, caso não visto e mudança de distribuição; medir resultado dentro do jogo, não agronomia real. Validar SaveSystem e efeitos da ação independentemente da explicação. Comparar abordagem atual, regra simples, CBR com adaptações e outras opções só se problema demonstrado. Pesquisa atual de CBR/eval e testes TS; sem introduzir ML por moda. Sem execução ou mudanças. NOT_RUN.
