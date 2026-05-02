# Changelog

Todas as mudanças relevantes deste projeto serão documentadas aqui.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

> **Convenção de versões:**
> - `MAJOR.MINOR.PATCH`
> - `MAJOR` → mudança incompatível com versão anterior (ex: redesign completo, mudança de stack)
> - `MINOR` → nova funcionalidade compatível com versão anterior (ex: nova tela, novo bloco)
> - `PATCH` → correção de bugs ou ajuste minor (ex: fix de layout, ajuste de regra)

---

## [Unreleased]

### Em andamento
- OnboardingPage — layout completo e lógica de salvar `future_identity_phrase`
- Configuração de Deep Link para OAuth mobile
- AddHabitPage — estrutura inicial

### Planejado (próximo sprint)
- HomePage — header com pontuação do dia
- HomePage — lista de hábitos pendentes ordenados por horário
- Custom Action `calcularPontosHabito`

---

## [0.1.0] — 2026-05-01

### ✅ Concluído nesta versão (baseline do projeto)

#### Supabase — Schema e Auth
- **Adicionado:** Tabela `profiles` com RLS (trigger automático de perfil no cadastro)
- **Adicionado:** Tabela `habits` com RLS
- **Adicionado:** Tabela `habit_logs` com RLS
- **Adicionado:** Tabela `daily_scores` com RLS
- **Adicionado:** Tabela `referrals` com RLS
- **Adicionado:** Storage bucket `avatars` com leitura pública
- **Adicionado:** Google OAuth configurado (Client ID e Secret)

#### FlutterFlow — Configuração
- **Adicionado:** Projeto criado e conectado ao Supabase via OAuth (`upgrademe-j5arkm`)
- **Adicionado:** Tema dark BoldVoice (Primary `#5B5FEF` / Secondary `#FF2D7E`)
- **Adicionado:** Tipografia Inter Tight definida
- **Adicionado:** AppState com 6 variáveis (`todayScore`, `isPlusActive`, `currentUserPlan`...)
- **Adicionado:** Plataformas Android + iOS + Web ativadas
- **Adicionado:** Custom Action `signInWithGoogle`

#### FlutterFlow — Bloco 1 (Auth)
- **Adicionado:** AuthPage com abas "Criar conta" / "Entrar" (Template Auth 2 adaptado)
- **Adicionado:** Botão "Entrar com Google" (criar conta e entrar) — chama `signInWithGoogle`
- **Adicionado:** Botão "Entrar" com autenticação por email → Navigate Automatically
- **Adicionado:** "Esqueceu a senha?" com Send Reset Password Email

#### GitHub — Documentação
- **Adicionado:** Repositório `upgrade-me-app` criado
- **Adicionado:** README.md com visão geral, stack, links e regras principais
- **Adicionado:** AGENTS.md — contexto master para agentes e colaboradores
- **Adicionado:** CHANGELOG.md (este arquivo)
- **Adicionado:** `.gitignore` para Flutter/FlutterFlow
- **Adicionado:** Estratégia de branches (main / develop / feature)
- **Adicionado:** `docs/ARCHITECTURE.md` — diagrama de arquitetura
- **Adicionado:** `docs/DATABASE_SCHEMA.md` — schema completo do Supabase
- **Adicionado:** `docs/BUSINESS_RULES.md` — regras de negócio
- **Adicionado:** `docs/USER_FLOWS.md` — fluxos de usuário
- **Adicionado:** `docs/DESIGN_SYSTEM.md` — design system
- **Adicionado:** `docs/DEV_GUIDE.md` — guia para desenvolvedores

---

## Como atualizar este arquivo

Ao concluir cada feature, sprint ou decisão importante:

1. Mova os itens de `[Unreleased]` para uma nova versão numerada
2. Adicione a data no formato `YYYY-MM-DD`
3. Categorize usando: **Adicionado**, **Alterado**, **Corrigido**, **Removido**, **Segurança**
4. Faça commit com a mensagem: `docs: update CHANGELOG v[versão]`

---

[Unreleased]: https://github.com/ltvmaker/upgrade-me-app/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/ltvmaker/upgrade-me-app/releases/tag/v0.1.0
