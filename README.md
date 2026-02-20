---

# 📋 Atividade — Engenharia de Requisitos

Este repositório contém a estrutura de documentação para **Requisitos Funcionais (RF)**, **Requisitos Não Funcionais (RNF)**, **Regras de Negócio (RN)** e modelo de **Pull Request**, conforme proposto pelo professor **Max Streicher Vallim**.

---

## 🎯 Objetivo da Atividade

Organizar e documentar os requisitos do sistema utilizando:

* Templates padronizados
* Issues no GitHub
* Pull Requests
* Checklist de validação

---

# 📌 Estrutura do Projeto

O projeto está organizado da seguinte forma:

```
📁 .github/
 ├── ISSUE_TEMPLATE/
 │    ├── requisito_funcional.md
 │    ├── requisito_nao_funcional.md
 │    └── regra_de_negocio.md
 │
 └── pull_request_template.md

📄 README.md
```

---

# 📝 Requisitos do Sistema

## 1️⃣ Requisitos Funcionais (RF)

### RF01 — Login do usuário

O sistema deve permitir que o usuário realize login com e-mail e senha.

### RF02 — Recuperar senha

O sistema deve permitir que o usuário solicite recuperação de senha por e-mail.

### RF03 — Atualização de perfil

O usuário pode alterar nome, foto e dados pessoais.

---

## 2️⃣ Requisitos Não Funcionais (RNF)

### RNF01 — Tempo de resposta

O sistema deve carregar telas principais em até **2 segundos**.

### RNF02 — Segurança

As senhas devem ser armazenadas utilizando **hash seguro (ex: bcrypt)**.

### RNF03 — Compatibilidade

O sistema deve funcionar nos navegadores:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox

---

## 3️⃣ Regras de Negócio (RN)

### RN01 — Maioridade

Para criar uma conta, o usuário deve ter mais de 18 anos.

### RN02 — Bloqueio por inatividade

Usuários inativos por mais de 90 dias devem ser marcados como inativos.

### RN03 — Limite de tentativas de login

Após 5 tentativas inválidas, a conta deve ser temporariamente bloqueada.

---

# 🧩 Templates Utilizados

## 📘 Template — Requisito Funcional (RF)

Inclui:

* Descrição
* Objetivo de Negócio
* Critérios de Aceitação
* Casos de Uso Relacionados

---

## 🛡 Template — Requisito Não Funcional (RNF)

Inclui:

* Descrição
* Critério de Verificação
* Área Impactada

---

## 📗 Template — Regra de Negócio (RN)

Inclui:

* Descrição
* Justificativa
* Requisitos Relacionados

---

## 📦 Template — Pull Request

Cada entrega deve ser feita via Pull Request contendo:

* Descrição
* Issues relacionadas
* Checklist de validação
* Evidências (prints ou logs, se aplicável)

---

# 🚀 Como Entregar a Atividade

1. Criar uma **branch** para cada requisito.
2. Criar uma **Issue** utilizando o template correto (RF, RNF ou RN).
3. Desenvolver/documentar o requisito.
4. Abrir um **Pull Request** vinculando à Issue.
5. Preencher corretamente o checklist.
6. Aguardar revisão.

---

# ✔ Critérios de Avaliação

* Uso correto dos templates
* Clareza na descrição dos requisitos
* Organização das Issues
* Uso adequado de Pull Requests
* Padronização e rastreabilidade

---

# 👨‍🏫 Professor

Atividade proposta por **Max Streicher Vallim**

---

Se quiser, posso adaptar o README para:

* 📚 Entrega individual
* 👥 Trabalho em grupo
* 🏫 Modelo acadêmico mais formal
* 💼 Modelo mais profissional (voltado para portfólio)
