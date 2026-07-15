# Git Workflow — Commits e Versionamento

← [README](../README.md) | [Tech Stack](tech-stack.md)

---

## Visão Geral

| Ferramenta | Função |
|---|---|
| Husky | Executa scripts (hooks) do Git automaticamente, como validar a mensagem de commit |
| commitlint | Valida se a mensagem de commit segue o padrão Conventional Commits |
| standard-version | Lê o histórico de commits e gera versão (semver) + changelog automaticamente |

---

## Por que padronizar commits

Sem padrão, mensagens de commit viram texto livre (`"ajustes"`, `"fix"`, `"wip"`) que não diz **o que mudou** nem **o impacto** da mudança. Isso tem dois custos:

1. **Histórico ilegível** — depois de algumas semanas, ninguém sabe o que cada commit fez sem abrir o diff.
2. **Versionamento manual e sujeito a erro** — decidir se uma mudança é patch, minor ou major vira uma decisão humana, feita de cabeça, cada vez.

O padrão escolhido é o **[Conventional Commits](https://www.conventionalcommits.org/)**: cada mensagem começa com uma "flag" (tipo) que descreve a natureza da mudança.

```
<tipo>(escopo opcional): <descrição>

[corpo opcional]

[rodapé opcional, ex: BREAKING CHANGE]
```

### Tipos principais

| Tipo | Quando usar | Efeito na versão |
|---|---|---|
| `feat` | Nova funcionalidade | minor (`1.1.0` → `1.2.0`) |
| `fix` | Correção de bug | patch (`1.1.0` → `1.1.1`) |
| `docs` | Alteração só em documentação | nenhum |
| `chore` | Configuração, dependências, tarefas de manutenção | nenhum |
| `refactor` | Mudança de código sem alterar comportamento | nenhum |
| `test` | Criação ou ajuste de testes | nenhum |
| `style` | Formatação, sem mudança de lógica (espaços, ponto e vírgula) | nenhum |
| `perf` | Melhoria de performance | patch |
| `BREAKING CHANGE` no rodapé | Mudança que quebra compatibilidade | major (`1.1.0` → `2.0.0`) |

### Exemplos

```
feat: adiciona endpoint de login com JWT
fix: corrige validação de email no cadastro de usuário
docs: atualiza guia da fase 1 com correção do docker-compose
chore: configura husky e commitlint
refactor: extrai validação de senha para um validator separado
```

---

## Como funciona a validação (Husky + commitlint)

1. Ao rodar `git commit`, o Git dispara o hook `commit-msg` (configurado em [`.husky/commit-msg`](../../.husky/commit-msg)).
2. Esse hook chama o `commitlint`, que verifica a mensagem contra as regras do [`commitlint.config.js`](../../commitlint.config.js) (que usa o preset `@commitlint/config-conventional`).
3. Se a mensagem não seguir o padrão, o **commit é rejeitado** antes de ser criado.

```bash
# ✗ rejeitado — sem tipo
git commit -m "ajustes no servidor"

# ✓ aceito
git commit -m "fix: corrige porta padrão do servidor Express"
```

O hook é instalado automaticamente ao rodar `npm install`, pelo script `"prepare": "husky"` no `package.json` — não é preciso nenhum passo manual depois do clone.

---

## Versionamento automático (standard-version)

A versão do projeto (`version` no `package.json`, seguindo [semver](https://semver.org/lang/pt-BR/): `MAJOR.MINOR.PATCH`) não é editada manualmente. Ela é calculada a partir dos commits feitos desde a última versão:

- Existe algum `feat`? → sobe **minor**.
- Existe algum `fix`? → sobe **patch**.
- Existe algum `BREAKING CHANGE`? → sobe **major**.

### Scripts disponíveis

```bash
npm run release        # decide a versão automaticamente com base nos commits
npm run release:patch   # força incremento de patch
npm run release:minor   # força incremento de minor
npm run release:major   # força incremento de major
```

Cada release:
1. Atualiza a `version` no `package.json`.
2. Gera/atualiza o `CHANGELOG.md` com as mudanças, agrupadas por tipo.
3. Cria um commit de release e uma tag Git (ex: `v1.1.0`).

> Releases são feitas manualmente, quando o autor decidir — a ferramenta não roda sozinha em cada commit, só quando `npm run release` é chamado.

---

## Benefícios práticos

- **Changelog gerado sozinho** — não é preciso lembrar o que mudou entre versões, o histórico de commits já é a fonte da verdade.
- **Versionamento consistente** — a decisão entre patch/minor/major deixa de ser subjetiva, é derivada do tipo de commit.
- **Histórico útil para debug** — `git log --oneline` já mostra a natureza de cada mudança sem precisar abrir cada diff.
- **Onboarding mais fácil** — qualquer pessoa (ou você mesmo, meses depois) entende rapidamente a evolução do projeto lendo os commits.

---

## Próximos documentos

- [Tech Stack →](tech-stack.md)
- [Arquitetura →](architecture.md)
