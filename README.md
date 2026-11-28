# java-agent-starter

Kit mínimo para desenvolver projetos Java / Spring Boot com agentes de IA (Codex ou Claude Code), usando as [skills do Matt Pocock](https://github.com/mattpocock/skills).

As skills fazem o trabalho: entrevista, spec, tickets, TDD e revisão. Este kit só entrega o **contexto** de que elas precisam, cada arquivo no lugar onde elas já procuram:

| Arquivo | Quem lê | Conteúdo |
|---|---|---|
| `AGENTS.md` | O agente, em toda sessão | 7 regras e ponteiros |
| `CODING_STANDARDS.md` | `/code-review` | Java, testes, package by component, ArchUnit |
| `docs/architecture.md` | O agente, antes de projetar | O C4 do projeto e o mapa de componentes |

## Começar um projeto

1. **Copie** `AGENTS.md`, `CODING_STANDARDS.md` e `docs/` para a raiz do projeto, e preencha os `<…>`.
2. **Instale as skills**, uma vez por máquina:
   - Codex: `codex plugin marketplace add mattpocock/skills` e depois `codex plugin add mattpocock-skills@mattpocock`.
   - Claude Code: `claude plugin install mattpocock-skills@claude-plugins-official`.
3. **Configure o repositório:** rode `/setup-matt-pocock-skills` e responda:
   - tracker: **Local markdown**;
   - glossário: **single-context**.
4. **Claude Code:** depois do setup, crie um `CLAUDE.md` contendo só a linha `@AGENTS.md`. Se o projeto já tiver um `CLAUDE.md`, mova o bloco `## Agent skills` para o `AGENTS.md` e acrescente `@AGENTS.md` na primeira linha, sem apagar o resto.

## O fluxo de cada feature

| # | Você faz | O que sai | Você confere |
|---|---|---|---|
| 1 | `/grill-with-docs` e conte a ideia | Decisões, `GLOSSARY.md`, ADRs | As respostas às perguntas |
| 2 | `/to-spec` | `.scratch/<feature>/spec.md` | Leia. Se estiver certo, escreva no topo da spec `Approved: <data>` |
| 3 | `/to-tickets` | `.scratch/<feature>/issues/01-….md`… | O tamanho e a ordem dos tickets. Aprove na conversa: a skill só grava os tickets depois do seu ok |
| 4 | Crie a branch: `git switch -c feat/<feature>` | — | — |
| 5 | "Implemente o ticket 01 com tdd" | Testes e código | Os seams propostos, **antes** do primeiro teste |
| 6 | Confira os testes (`./gradlew check`) e **faça você o commit** | Commit na branch | Se a suíte está verde |
| 7 | **Numa sessão nova:** `/code-review main` | Achados nos eixos Standards e Spec | Corrija e repita o passo 7 até não haver achados graves |
| 8 | Próximo ticket: volte ao 5 | — | — |
| 9 | No fim da feature: `/retro` (opcional) | Sugestões para melhorar `AGENTS.md` e `CODING_STANDARDS.md` | Quais aceitar |

Por que commitar antes da revisão: a `/code-review` compara um ponto fixo (`main`) com o seu último commit. Sem commit, ela não vê nada.

Por que sessão nova na revisão: quem revisa não deve ter o contexto de quem implementou.

## Erros comuns

- **Pular a aprovação da spec.** O agente implementa o que entendeu, não o que você queria.
- **Deixar o agente escolher os seams.** Os testes acabam presos a detalhes internos e quebram a cada refatoração.
- **Revisar na mesma sessão.** O revisor "concorda" com o que acabou de escrever.
- **Pôr regras de código no `AGENTS.md`.** Ele fica enorme e é lido em toda sessão. Regras de código vão para o `CODING_STANDARDS.md`.
- **Usar `/implement`.** Ela faz commit sozinha.

## Para outras stacks

Mantenha o `AGENTS.md` e o `docs/architecture.md`. Reescreva o `CODING_STANDARDS.md` para a nova stack, mantendo a §2 (um componente = um pacote ou pasta, só a interface pública exposta, checagem automática de fronteiras).
