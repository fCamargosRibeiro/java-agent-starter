# AGENTS.md

<!-- Copiado do java-agent-starter. O setup das skills acrescenta abaixo um bloco "## Agent skills"; não apague esse bloco. -->

## Projeto

<Uma frase: o que este projeto faz.>

Antes de projetar ou implementar, leia:

- `docs/architecture.md`: componentes, fronteiras e decisões de arquitetura;
- `CODING_STANDARDS.md`: padrões de código e de testes, cobrados na revisão;
- `GLOSSARY.md` e `docs/adr/`, se existirem.

## Regras

1. **Não implemente sem spec e tickets aprovados por mim.** Aprovado = a spec tem, no topo, uma linha `Approved: <data>` escrita por mim. O label `ready-for-agent` sozinho não autoriza.
2. **Use a skill `tdd` para implementar.** Combine comigo os seams (onde os testes ficam) antes do primeiro teste. Prefira a interface pública do componente (`api`).
3. **Só o que foi pedido.** Nada de features extras, abstrações "para o futuro" ou mudanças fora do ticket. Se faltar informação, pare e pergunte.
4. **Sem autorização explícita, nada de:** commit, push, merge, PR, apagar arquivos ou descartar alterações. Não use `/implement` nem `/implement-spec`, porque elas fazem commit sozinhas.
5. **Nunca grave segredos** (tokens, senhas, chaves) em arquivos, logs ou mensagens.
6. **Conflito entre spec, ADR e código: pare e me mostre.** Não altere a spec para justificar o código.
7. **Não diga que rodou algo sem ter rodado.** Mostre o comando e o resultado dos testes.

## Testes

- Linux / macOS: `./gradlew check`
- Windows (PowerShell): `.\gradlew.bat check`

Specs e tickets ficam em `.scratch/` e são versionados. Não coloque `.scratch/` no `.gitignore`.
