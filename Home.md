# Guia de Termos — `solo-spec-kit`

Bem-vindo(a)! Esta Wiki traduz **todos os termos técnicos, siglas e métodos** usados no [solo-spec-kit](https://github.com/Rafaelp122/solo-spec-kit) para linguagem simples, com exemplos práticos de projetos solo.

> **Esta Wiki não entra no seu projeto.** Ao clicar em **"Use this template"** no GitHub, somente os arquivos de `main` são copiados — esta Wiki fica num repositório separado apenas para consulta.

---

## Por onde começar?

Você **não** precisa ler tudo antes de programar. Siga o nível do seu projeto:

1. **Nível 1 (Protótipo / Spike):** leia apenas [Fundamentos e Escopo](Fundamentos-e-Escopo) e a caixa básica abaixo.
2. **Nível 2 (Produto Solo / Portfólio):** some [Domínio e Fatiamento](Dominio-e-Fatiamento), [Especificação, Regras e Qualidade](Especificacao-Regras-e-Qualidade) e [Arquitetura e ADRs](Arquitetura-e-ADRs).
3. **Nível 3 (Cliente Externo ou Dados / BI):** adicione [Dados, BI e Contratos](Dados-BI-e-Contratos) e as seções de entrevista em [Domínio e Fatiamento](Dominio-e-Fatiamento).
4. **Esbarrou numa sigla solta?** Vá direto ao [Glossário de Siglas (A–Z)](Glossario-de-Siglas-A-Z).

---

## Noções Básicas de Arquivos e Git (para quem está começando)

| Termo | Explicação simples |
| --- | --- |
| **Agent Skill (`SKILL.md`)** | Guia modular em `.agents/skills/<nome>/SKILL.md` que a IA carrega sob demanda para executar tarefas específicas (criar Issue, spec, ADR, contrato de dados ou revisar Gate 6). |
| **`AGENTS.md`** | Arquivo na raiz com regras do projeto lido automaticamente por agentes de IA (Antigravity, Codex, Gemini CLI, Cursor, Copilot CLI). |
| **API** | Interface que permite um sistema conversar com outro pela rede (ex.: o app pedir dados ao servidor). |
| **Boilerplate** | Código repetitivo pronto que você copia para começar um projeto com um framework. Este kit **não** traz código/boilerplate — só documentação. |
| **CLI / `justfile`** | CLI é programa usado no terminal; `justfile` é um arquivo de atalhos de comando executado com `just` (ex.: `just new-adr "Banco"`). |
| **Commit / PR** | *Commit* salva uma alteração no histórico do Git com uma mensagem; *PR* (*Pull Request*) é o pedido de revisão/integração de alterações no GitHub. |
| **CSV** | Planilha em texto simples com valores separados por vírgula (abre no Excel, Google Sheets ou Python). |
| **HTML (`<!-- ... -->`)** | Comentário invisível na tela renderizada do GitHub, usado nos templates para dar dicas de preenchimento sem poluir o texto final. |
| **IDE** | Editor de código completo (ex.: VS Code). |
| **JSON** | Formato de texto leve para trocar dados entre sistemas usando pares `{ "chave": "valor" }`. |
| **JWT** | Tipo de "crachá digital" assinado usado em login (*JSON Web Token*). Aparece só como exemplo no comando `just new-adr` do `README.md`. |
| **SQL** | Linguagem padrão para consultar e alterar dados em bancos relacionais. |
| **YAML** | Formato de texto estruturado por indentação (espaços), comum em configurações e contratos de dados. |
