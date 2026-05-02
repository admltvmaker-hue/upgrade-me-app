# Meu Upgrade App

> **Pequenos hábitos. Progresso real.**

Sistema de produtividade gamificada para transformar pequenos hábitos diários em progresso físico, mental e financeiro.

---

## 📌 Visão Geral

O **Meu Upgrade App** é um aplicativo mobile/web que ajuda pessoas a saírem do automático e transformarem intenção em rotina consistente. Através de gamificação com propósito, o app transforma a execução diária em algo visual, mensurável e emocionalmente recompensador.

**Domínio oficial:** [meuupgrade.app](https://meuupgrade.app)  
**Instagram:** [@meuupgradeapp](https://instagram.com/meuupgradeapp)  
**TikTok:** [@meuupgradeapp](https://tiktok.com/@meuupgradeapp)

---

## 🏗️ Stack Tecnológica

| Camada | Tecnologia | Detalhes |
|--------|-----------|---------|
| **Frontend / App** | [FlutterFlow](https://flutterflow.io) | Projeto: `upgrademe-j5arkm` |
| **Backend / Banco** | [Supabase](https://supabase.com) | Auth, Database, Storage, Edge Functions |
| **Autenticação** | Supabase Auth + Google OAuth | Email/senha + login social |
| **Storage** | Supabase Storage | Bucket: `avatars` |
| **Pagamentos** | RevenueCat / Stripe / Mercado Pago | *(roadmap)* |
| **Notificações** | OneSignal / Firebase | *(roadmap)* |
| **Deploy** | FlutterFlow Hosting | Web; Android + iOS via lojas |

---

## 🎯 Os Três Pilares

| Pilar | Descrição |
|-------|-----------|
| 💪 **Físico** | Saúde, corpo, energia, autocuidado, sono, movimento |
| 🧠 **Mental** | Foco, clareza, disciplina, rotina, regulação emocional |
| 💰 **Financeiro** | Organização financeira, produtividade, carreira, renda |

---

## 🚀 Status do Projeto

**Fase atual:** MVP em construção  
**Versão:** 0.1.0 (pré-lançamento)

Consulte o [CHANGELOG.md](./CHANGELOG.md) para histórico de versões.  
Consulte a [planilha de backlog](https://docs.google.com/spreadsheets/d/108aazpsn2KONMjRnbZ5oAQX19Uh0v3XG6YAqKOj3L1g) para status detalhado das tarefas.

### Progresso do MVP

| Área | Concluído | Em andamento | Pendente |
|------|-----------|--------------|---------|
| Supabase (schema + auth) | ✅ 5 tabelas + OAuth | 🔄 Deep Link, Índices | Pendente |
| FlutterFlow (config) | ✅ Projeto, tema, AppState | 🔄 Onboarding | Auth ✅ |
| Documentação GitHub | ✅ Setup completo | — | Docs adicionais |
| Publicação | — | — | Play Store + App Store |

---

## 📁 Estrutura do Repositório

```
upgrade-me-app/
├── README.md               # Este arquivo — visão geral do projeto
├── AGENTS.md               # Contexto master para agentes de IA e colaboradores
├── CHANGELOG.md            # Histórico de versões (padrão Keep a Changelog)
├── .gitignore              # Flutter/FlutterFlow
│
└── docs/
    ├── ARCHITECTURE.md     # Diagrama e visão de arquitetura do sistema
    ├── DATABASE_SCHEMA.md  # Schema completo do Supabase (tabelas, campos, RLS)
    ├── BUSINESS_RULES.md   # Regras de negócio: pontuação, planos, trial, referrals
    ├── USER_FLOWS.md       # Fluxos de usuário: onboarding, hábito diário, upgrade
    ├── DESIGN_SYSTEM.md    # Design system: cores, tipografia, componentes
    └── DEV_GUIDE.md        # Guia para desenvolvedores: setup, contribuição, padrões
```

---

## 🔗 Links Importantes

| Recurso | Link |
|---------|------|
| FlutterFlow (projeto) | [upgrademe-j5arkm](https://app.flutterflow.io/project/upgrademe-j5arkm) |
| Supabase (projeto) | Dashboard Supabase |
| Backlog do projeto | [Planilha Google Sheets](https://docs.google.com/spreadsheets/d/108aazpsn2KONMjRnbZ5oAQX19Uh0v3XG6YAqKOj3L1g) |
| Contexto master (Docs) | [Google Docs — AGENTS.md v1.2](https://docs.google.com/document/d/1wdPhUs2xi3Ze0cxbly-xjyt4tzjsPeKTr16wuusaFvc) |

---

## 🌿 Estratégia de Branches

Este projeto usa o **GitHub Flow simplificado**:

```
main         ← produção estável (protegida)
develop      ← integração de features em desenvolvimento
feature/*    ← novas funcionalidades (ex: feature/onboarding-page)
fix/*        ← correções de bugs (ex: fix/auth-redirect)
docs/*       ← atualizações de documentação
```

**Regra:** nenhum commit direto em `main`. Todo código entra via Pull Request com revisão.

---

## ⚙️ Como Contribuir (para desenvolvedores)

> Consulte o [Guia do Desenvolvedor](./docs/DEV_GUIDE.md) para instruções completas.

**Passos rápidos:**

1. Clone o repositório:
   ```bash
   git clone https://github.com/ltvmaker/upgrade-me-app.git
   cd upgrade-me-app
   ```

2. Crie uma branch para sua feature:
   ```bash
   git checkout develop
   git checkout -b feature/nome-da-feature
   ```

3. Faça suas alterações, commit e abra um Pull Request para `develop`.

---

## 📋 Regras de Negócio Principais

> Documentação completa em [docs/BUSINESS_RULES.md](./docs/BUSINESS_RULES.md)

- Todo novo usuário recebe **21 dias de acesso Plus** (trial automático)
- Pontuação máxima diária: **100 pontos**
- Hábito concluído no prazo: **100%** dos pontos | Atrasado: **50%** | Não concluído: **0%**
- Plano gratuito: até **3 hábitos ativos**
- Plano Plus: hábitos ilimitados + histórico + gráficos avançados + desafios
- Cada usuário tem um **hábito foco** (⭐) com peso dobrado na pontuação
- Sistema de referrals: cada amigo convertido rende **+21 dias de Plus** (teto: 90 dias)

---

## 💡 Modelo de Negócio

| Plano | Preço | Funcionalidades |
|-------|-------|----------------|
| **Free** | R$ 0 | Até 3 hábitos, pontuação básica |
| **Plus** | R$ 24,90/mês | Hábitos ilimitados, histórico completo, gráficos, desafios, IA |

---

## 📄 Licença

Projeto proprietário — todos os direitos reservados.  
© 2026 Meu Upgrade App / LTV Maker

---

## 👤 Fundadora

**Ingrid Corrêa** — Fundadora e Product Owner  
[adm.ltvmaker@gmail.com](mailto:adm.ltvmaker@gmail.com)
