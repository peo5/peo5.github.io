---
layout: "../../../layouts/ProjectMarkdownLayout.astro"
title: "Overview"
projectTitle: "TCC Project"
menuItems: [
  { label: "Overview", href: "/projects/tcc" },
  { label: "Monograph", href: "/projects/tcc/monograph" },
  { label: "Poster", href: "/projects/tcc/poster" },
  { label: "Proposal", href: "/projects/tcc/proposal" }
]
externalLinks: [
  { label: "Code on GitHub", href: "https://github.com/peo5/chc-proposer" }
]
---

# Training Small Language Models for Formal Program Verification

**Student:** Pedro Matheus Simões Ferreira<br>
**Advisor:** Prof. Dr. Ana Cristina Vieira de Melo<br>
MAC0499 — Trabalho de Formatura Supervisionado, Bachelor of Computer Science, IME-USP, 2026

## Abstract

Proving that a program is safe can be reduced to finding an inductive invariant, which is cheap to check but hard to find. We encode programs and their safety properties as Constrained Horn Clauses (CHC), a common target into which verifiers for many programming languages and verification tasks translate their problems, so progress on CHC serves all of them. We study whether a small language model can propose the conjuncts of an invariant that a template engine cannot build. The engine selects useful conjuncts with the Houdini algorithm, and an independent checker verifies every result. We fine-tuned Qwen3-4B on examples written by a frontier model, and evaluated it on generated problems and on CHC-COMP benchmark problems. Within the distribution of its training generator, the model learns the task well, closing about a third of the generated test problems the engine leaves open, and up to three quarters of those that are very similar to a training problem. The problems it closes are not easy. On the small benchmark problems that the generator uses as reference, the model closes 10 to 12 of 31 that the engine combined with the Spacer solver cannot. Problems generated from different ideas from training close much less often, even when comparing within the same structural distance from training. On held-out benchmark problems the gain is also small. Of 21 problems the engine leaves open, the model closes one that the engine combined with Spacer does not, and on a broader set of 89 it closes one that the engine combined with Spacer also closes. More data, more epochs, reinforcement learning and reasoning did not widen its reach, but a larger model did. These results suggest that the distribution of the generator bounds what the model can reach, and point to making the generator closer to benchmark problems as a next step.

## Resumo

Provar que um programa é seguro se reduz a encontrar um invariante indutivo. Tais invariantes são fáceis de verificar, mas difíceis de encontrar. Codificamos programas e suas propriedades de segurança como cláusulas de Horn com restrições (CHC, do inglês _Constrained Horn Clauses_), um formato comum para o qual verificadores de diferentes linguagens de programação e diferentes tarefas de verificação traduzem seus problemas. Dessa forma, avanços na verificação de CHC se aplicam a todos eles. Investigamos se um modelo de linguagem pequeno consegue propor os termos da conjunção de um invariante que um enumerador de _templates_ não consegue construir. O enumerador filtra os termos úteis para o invariante usando o algoritmo Houdini, e um verificador independente confere todos os resultados. Fizemos o _fine tuning_ do Qwen3-4B com exemplos escritos por um modelo de fronteira e o avaliamos em problemas gerados e em problemas de benchmark da CHC-COMP. Dentro da distribuição do gerador de treinamento, o modelo aprende bem a tarefa. Ele resolve cerca de um terço dos problemas gerados que o enumerador não consegue resolver e até três quartos dos que são mais similares aos problemas de treinamento. Os problemas que ele resolve não são fáceis. Nos problemas de benchmark pequenos que o gerador usa de referência, o modelo resolve de 10 a 12 de 31 que o enumerador com o _solver_ Spacer não consegue resolver. Problemas escritos a partir de ideias diferentes são bem menos resolvidos, mesmo quando comparando a uma mesma distância estrutural. Nos benchmarks reservados, os problemas resolvidos também são raros. Dos 21 problemas que o enumerador deixa em aberto, o modelo resolve um que o enumerador com o Spacer não resolve e, em um conjunto maior de 89 problemas, resolve um que o enumerador com o Spacer também resolve. Mais dados, mais épocas, aprendizado por reforço e raciocínio não ampliaram o alcance do modelo, mas um modelo maior, ampliou. Esses resultados sugerem que a distribuição do gerador limita o que o modelo consegue alcançar, e apontam para tornar o gerador mais próximo dos problemas do benchmark como um próximo passo.
