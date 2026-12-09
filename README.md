# Olá, eu sou o Bruno Massayuki Atae 👋

**Em transição de carreira para Engenharia de Dados e IA** · São Paulo, Brasil

Trabalhei 10 anos (2016–2026) na área administrativa de uma empresa de produtos alimentícios, cuidando de planilhas,
relatórios, faturas e notas fiscais, com apoio a RH e logística. Foi lidando com os dados da operação todo dia que
decidi migrar para tecnologia: hoje estudo Python e SQL e construí um assistente com IA como projeto de portfólio.

🎯 **Busco:** vaga júnior em Engenharia de IA, Engenharia de Dados ou Automação com IA, em São Paulo ou remoto.

---

## 🚀 Projeto em destaque: [OrquestrIA](https://github.com/BrunoAtae/orquestrIA-v5)

Um assistente pessoal com IA que não inventa: **a IA propõe, o Python decide, executa e prova.**

- A IA só traduz o pedido em português para uma ação de uma **lista fechada de 78 tipos**, validada pelo Pydantic.
- **Permissões fixas no código (P0/P1/P2):** o que é sensível espera o "sim" do usuário, e a IA não muda isso.
- **Contrato de evidência:** nada vai para "concluído" sem prova verificável, como o id do evento criado.
- **Conteúdo é dado, não ordem:** texto de e-mail e de arquivo fica em quarentena, contra *prompt injection*.
- **2.136 testes** no CI (GitHub Actions) com **Postgres de verdade**, incluindo testes de concorrência.
- **Demo com um comando** (`./demo.sh`, com Docker), sem precisar de conta nenhuma.

**Meu papel:** defini o problema, os princípios de segurança, os níveis de permissão e as prioridades, operei a
infraestrutura (Supabase e Railway) e revisei cada pull request. O código foi escrito pelo Claude Code, trabalhando
sob essas regras.

**Stack:** Python 3.12 · FastAPI · Pydantic v2 · PostgreSQL com pgvector (Supabase) · Docker · GitHub Actions ·
Flutter · Claude

### 💡 O que aprendi construindo

- **Especificar bem vale mais que digitar código:** uma regra escrita e verificável segura um agente de IA melhor
  que revisão no olho.
- **Conferência automática paga cedo:** depois de um erro 500 em produção causado por uma biblioteca que mudou, o CI
  passou a pegar esse tipo de quebra antes de chegar ao servidor.
- **Teste não pode tocar o mundo real:** um teste chegou a criar lembretes de verdade na Agenda; hoje uma regra
  proíbe teste de usar serviço real.

---

## 🧰 Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346)

## 📚 Agora

- Estudando **Python** e **SQL** num plano intensivo
- Próximo passo: análise de dados com **Pandas** e um projeto com dados reais

## 🤝 Contato

💼 [linkedin.com/in/brunoatae](https://www.linkedin.com/in/brunoatae/)

<details>
<summary>🇺🇸 In English</summary>

<br>

Career changer moving into **Data and AI Engineering** after 10 years in administrative operations (spreadsheets,
reports, invoices, HR and logistics support). I built **[OrquestrIA](https://github.com/BrunoAtae/orquestrIA-v5)**,
an AI assistant where the model only proposes and a tested Python engine decides, executes and proves every action
(2,136 tests on a real Postgres in CI). I defined the problem, the safety principles and the permission levels and
reviewed every pull request; the code was written by Claude Code under those rules.

Looking for junior AI Engineering, Data Engineering or AI Automation roles in São Paulo or remote. English: B2.

</details>
