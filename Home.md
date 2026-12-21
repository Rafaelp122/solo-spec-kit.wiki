# Guia de Termos — `solo-spec-kit`

Bem-vindo(a)! Esta Wiki traduz **todos os termos técnicos, siglas e métodos** usados no [solo-spec-kit](https://github.com/Rafaelp122/solo-spec-kit) para linguagem simples, com exemplos práticos de projetos solo.

> **Esta Wiki não entra no seu projeto.** Ao clicar em **"Use this template"** no GitHub, somente os arquivos de `main` são copiados — esta Wiki fica num repositório separado apenas para consulta.
>
> **Prefere ver funcionando na prática?** Veja o exemplo completo ponta a ponta em [`docs/examples/mini-pedidos/`](https://github.com/Rafaelp122/solo-spec-kit/tree/main/docs/examples/mini-pedidos).

---

## Os 8 termos que realmente importam no dia a dia

Se você já programa e não quer ler um dicionário inteiro, foque apenas nestes oito — o restante desta Wiki é consulta opcional (a maioria das siglas acadêmicas fica isolada no [`PLAYBOOK.md`](https://github.com/Rafaelp122/solo-spec-kit/blob/main/PLAYBOOK.md)):

1. **[Non-Goals](Fundamentos-e-Escopo#non-goals)** — o contrato do que fica fora da v1 (freio contra *scope creep*).
2. **[Fatia Vertical](Dominio-e-Fatiamento#fatia-vertical)** — entrega ponta a ponta de 1–3 dias com valor observável.
3. **[SPIDR](Dominio-e-Fatiamento#spidr)** — 5 formas práticas de quebrar fatias grandes demais.
4. **[EARS](Especificacao-Regras-e-Qualidade#ears-6-padrões)** — 6 moldes curtos de frase para regras sem ambiguidade.
5. **[Gherkin](Especificacao-Regras-e-Qualidade#gherkin)** — exemplos `Dado / Quando / Então` que viram testes.
6. **[Regra dos "3 meses"](Arquitetura-e-ADRs#regra-dos-3-meses)** — filtro para criar ADR só quando vale a pena lembrar depois.
7. **[Grão](Dados-BI-e-Contratos#grão-grain)** — o que exatamente 1 linha representa (evita soma duplicada em BI/ETL).
8. **[ODCS v3.2.0](Dados-BI-e-Contratos#odcs-v320-sla-freshnesslatency-availability-deprecated)** — padrão atual em YAML para contratos de dados.

---

## Por onde começar?

Você **não** precisa ler tudo antes de programar. Siga o nível do seu projeto:

1. **Nível 1 (Protótipo / Spike — opcional):** para um experimento de 30 min, um `README.md` curto basta. Se quiser `AGENTS.md`, Issue Forms e `just check` prontos, leia apenas [Fundamentos e Escopo](Fundamentos-e-Escopo) e a caixa básica abaixo.
2. **Nível 2 (Produto Solo / Portfólio):** some [Domínio e Fatiamento](Dominio-e-Fatiamento), [Especificação, Regras e Qualidade](Especificacao-Regras-e-Qualidade) e [Arquitetura e ADRs](Arquitetura-e-ADRs).
3. **Nível 3 (Cliente Externo ou Dados / BI):** adicione [Dados, BI e Contratos](Dados-BI-e-Contratos) e as seções de entrevista em [Domínio e Fatiamento](Dominio-e-Fatiamento).
4. **Esbarrou numa sigla solta?** Vá direto ao [Glossário de Siglas (A–Z)](Glossario-de-Siglas-A-Z).

---

## Noções Básicas de Arquivos e Git (para quem está começando)

| Termo | Explicação simples |
| --- | --- |
| **Agent Skill (`SKILL.md`)** | Skill única em `.agents/skills/solo-spec-kit/SKILL.md` com guias modulares em `references/` que a IA carrega conforme o cenário (inicialização, Issue, spec/DMN, ADR, contrato de dados ou fechamento Gate 6 com `just check`). |
| **`AGENTS.md`** | Arquivo na raiz com regras do projeto suportado em versões recentes de Antigravity, Codex, Gemini CLI, Cursor e Copilot CLI. Versões antigas ou configs específicas podem usar arquivos-ponte (`GEMINI.md`, `.cursor/rules/`, `.github/copilot-instructions.md`). |
| **API** | Interface que permite um sistema conversar com outro pela rede (ex.: o app pedir dados ao servidor). |
| **Boilerplate** | Código repetitivo pronto que você copia para começar um projeto com um framework. Este kit **não** traz código/boilerplate — só documentação e o utilitário local `scripts/solo_kit.py`. |
| **CLI / `justfile`** | CLI é programa usado no terminal; `justfile` guarda atalhos executados com `just` (ou direto via `python3 scripts/solo_kit.py`): `init-* --dry-run`/`--force`, `new-adr` (já atualiza índice), `new-spec`, `new-dmn` e `check`. |
| **Commit / PR** | *Commit* salva uma alteração no histórico do Git com uma mensagem; *PR* (*Pull Request*) é o pedido de revisão/integração de alterações no GitHub (com checklist em `.github/PULL_REQUEST_TEMPLATE.md`). |
| **CSV** | Planilha em texto simples com valores separados por vírgula (abre no Excel, Google Sheets ou Python). |
| **HTML (`<!-- ... -->`)** | Comentário invisível na tela renderizada do GitHub, usado nos templates para dar dicas de preenchimento sem poluir o texto final. |
| **IDE** | Editor de código completo (ex.: VS Code). |
| **Issue Forms (`.yml`)** | Formulários YAML do GitHub (`.github/ISSUE_TEMPLATE/vertical-slice.yml` e `spike.yml`) que estruturam campos obrigatórios ao abrir uma Issue. |
| **JSON** | Formato de texto leve para trocar dados entre sistemas usando pares `{ "chave": "valor" }`. |
| **JWT** | Tipo de "crachá digital" assinado usado em login (*JSON Web Token*). Aparece só como exemplo no comando `just new-adr` do `README.md`. |
| **SQL** | Linguagem padrão para consultar e alterar dados em bancos relacionais. |
| **YAML** | Formato de texto estruturado por indentação (espaços), comum em configurações, Issue Forms e contratos de dados. |
