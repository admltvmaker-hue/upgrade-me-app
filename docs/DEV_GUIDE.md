# Guia do Desenvolvedor — Meu Upgrade App

> **Última atualização:** Maio 2026  
> Este guia é para desenvolvedores que se juntam ao projeto. Leia do início ao fim antes de tocar em qualquer código.

---

## 1. Visão Geral do Projeto

O **Meu Upgrade App** é um aplicativo mobile/web de produtividade gamificada construído com:

- **FlutterFlow** (frontend / UI no-code com código exportável em Flutter/Dart)
- **Supabase** (banco de dados PostgreSQL, autenticação, storage, edge functions)

Antes de qualquer coisa, leia:
- [README.md](../README.md) — visão geral, stack, links
- [AGENTS.md](../AGENTS.md) — contexto estratégico do produto
- [docs/ARCHITECTURE.md](./ARCHITECTURE.md) — como o sistema funciona
- [docs/BUSINESS_RULES.md](./BUSINESS_RULES.md) — regras de negócio
- [docs/DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) — schema completo do banco

---

## 2. Acesso aos Sistemas

> ⚠️ Solicite acesso à fundadora (Ingrid) antes de iniciar qualquer trabalho.

| Sistema | URL | Acesso |
|---------|-----|--------|
| FlutterFlow | [app.flutterflow.io/project/upgrademe-j5arkm](https://app.flutterflow.io/project/upgrademe-j5arkm) | Convidar via email |
| Supabase | Dashboard Supabase | Convidar como collaborator |
| GitHub | [github.com/ltvmaker/upgrade-me-app](https://github.com/ltvmaker/upgrade-me-app) | Convidar como collaborator |
| Backlog | [Planilha de tarefas](https://docs.google.com/spreadsheets/d/108aazpsn2KONMjRnbZ5oAQX19Uh0v3XG6YAqKOj3L1g) | Compartilhada |

---

## 3. Setup do Ambiente Local (Código Exportado)

> Esta seção se aplica **somente** se o código for exportado do FlutterFlow para desenvolvimento local. Para trabalhar diretamente no FlutterFlow, vá para a seção 4.

### Pré-requisitos

```bash
# Flutter SDK (versão estável mais recente)
flutter --version   # deve ser >= 3.x

# Dart SDK (vem com Flutter)
dart --version

# Git
git --version

# VS Code ou Android Studio (recomendados)
```

### Clonar o Repositório

```bash
git clone https://github.com/ltvmaker/upgrade-me-app.git
cd upgrade-me-app
```

### Configurar Variáveis de Ambiente

```bash
# Criar arquivo .env na raiz (NUNCA commitar este arquivo)
cp .env.example .env  # se existir
```

Preencher com as chaves do Supabase (solicitar à Ingrid):
```
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJ...
```

### Instalar Dependências

```bash
flutter pub get
```

### Rodar o Projeto

```bash
# Web
flutter run -d chrome

# Android (com emulador ou dispositivo conectado)
flutter run -d android

# iOS (requer Mac com Xcode)
flutter run -d ios
```

---

## 4. Trabalhando no FlutterFlow

O FlutterFlow é a principal ferramenta de desenvolvimento do app. A maior parte do trabalho acontece lá.

### Estrutura do Projeto no FlutterFlow

```
Pages (Telas):
├── AuthPage              ✅ Concluída
├── OnboardingPage        🔄 Em andamento
├── AddHabitPage          🔲 Pendente
├── HomePage              🔲 Pendente
├── DashboardPage         🔲 Pendente
├── ProfilePage           🔲 Pendente
└── PaywallPage           🔲 Pendente

Custom Actions (Dart):
├── signInWithGoogle      ✅ Concluída
└── calcularPontosHabito  🔲 Pendente

App State:
├── todayScore            ✅
├── todayMaxPoints        ✅
├── isPlusActive          ✅
├── currentUserPlan       ✅
├── selectedPeriod        ✅
└── isFocusHabit          ✅
```

### Convenções de Nomenclatura no FlutterFlow

| Tipo | Convenção | Exemplo |
|------|-----------|---------|
| Pages | PascalCase + "Page" | `AddHabitPage` |
| Custom Actions | camelCase | `calcularPontosHabito` |
| AppState vars | camelCase | `todayScore` |
| Backend queries | camelCase descritivo | `getHabitsByUserToday` |
| Widgets reutilizáveis | PascalCase + sufixo | `HabitCardWidget` |

---

## 5. Estratégia de Branches

```
main        ← produção estável (PROTEGIDA — não commitar diretamente)
develop     ← integração contínua de features
feature/*   ← novas funcionalidades
fix/*       ← correções de bugs
docs/*      ← atualizações de documentação
```

### Workflow de Contribuição

```bash
# 1. Sempre partir do develop atualizado
git checkout develop
git pull origin develop

# 2. Criar branch para sua tarefa
git checkout -b feature/onboarding-page

# 3. Trabalhar, commitar regularmente
git add .
git commit -m "feat: add OnboardingPage structure and layout"

# 4. Push e abrir Pull Request para develop
git push origin feature/onboarding-page
# → Abrir PR no GitHub: feature/onboarding-page → develop
```

---

## 6. Convenção de Commits

Seguimos o padrão **Conventional Commits**:

```
tipo(escopo): descrição breve em minúsculas

feat     → nova funcionalidade
fix      → correção de bug
docs     → documentação
style    → formatação, sem mudança de lógica
refactor → refatoração sem nova feature ou fix
test     → testes
chore    → tarefas de manutenção, dependências
```

### Exemplos

```bash
git commit -m "feat(onboarding): add identity phrase input field"
git commit -m "fix(auth): correct redirect after google oauth"
git commit -m "docs: update DATABASE_SCHEMA with habit indexes"
git commit -m "feat(scoring): implement calcularPontosHabito custom action"
git commit -m "fix(home): show ATRASADO badge when past deadline_time"
```

---

## 7. Supabase — Guia Prático

### Acesso ao Dashboard

Todas as operações no banco durante o desenvolvimento devem ser feitas via:
1. Supabase Dashboard → SQL Editor (para migrations e queries)
2. FlutterFlow → Supabase Integration (para queries no app)

### Rodar uma Migration

```sql
-- Exemplo: adicionar campo future_identity_phrase
ALTER TABLE profiles
ADD COLUMN IF NOT EXISTS future_identity_phrase text;
```

> Sempre documentar a migration em [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) após aplicar.

### Testar RLS

No SQL Editor do Supabase, testar queries como usuário autenticado:

```sql
-- Simular query como usuário específico
SET LOCAL role = authenticated;
SET LOCAL request.jwt.claims = '{"sub": "uuid-do-usuario"}';

SELECT * FROM habits WHERE user_id = auth.uid();
```

---

## 8. Checklist Antes de Abrir um Pull Request

Antes de pedir revisão, verifique:

- [ ] O código compila sem erros (`flutter build` ou teste no FlutterFlow)
- [ ] As mudanças estão descritas no CHANGELOG.md (seção `[Unreleased]`)
- [ ] Nenhuma chave, secret ou variável de ambiente foi commitada
- [ ] As regras de negócio implementadas batem com [BUSINESS_RULES.md](./BUSINESS_RULES.md)
- [ ] O schema do banco documentado em [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) está atualizado
- [ ] A branch está baseada em `develop` (não em `main`)
- [ ] O título do PR segue o padrão: `feat: descrição` ou `fix: descrição`

---

## 9. Decisões Técnicas Importantes

### Por que não usar o Flutter padrão? Por que FlutterFlow?

A fundadora do projeto (Ingrid) trabalha no-code e precisa de autonomia para construir e iterar telas. O FlutterFlow permite isso sem abrir mão da capacidade de exportar código Flutter real quando necessário para lógicas mais complexas.

**Implicação para o dev:** Toda lógica simples (navegação, formulários, queries básicas) fica no FlutterFlow. Lógicas complexas (cálculo de pontuação, integração com pagamentos, referrals) vão em **Custom Actions** em Dart.

### Limite de hábitos no plano Free

A validação dos 3 hábitos deve acontecer em **duas camadas**:
1. **FlutterFlow (UI):** verificar antes de abrir AddHabitPage → se já tem 3, ir para Paywall
2. **Supabase (opcional):** check via trigger ou RLS para evitar bypass via API

### RLS em todas as tabelas

Nunca desativar RLS nas tabelas de produção. Todos os dados do usuário devem ser acessíveis somente pelo próprio usuário (`auth.uid() = user_id`).

---

## 10. Contato e Suporte

| Papel | Contato |
|-------|---------|
| **Fundadora / Product Owner** | Ingrid Corrêa — adm.ltvmaker@gmail.com |
| **Dúvidas de produto** | Consulte AGENTS.md + BUSINESS_RULES.md primeiro |
| **Bugs e tarefas** | [Backlog no Google Sheets](https://docs.google.com/spreadsheets/d/108aazpsn2KONMjRnbZ5oAQX19Uh0v3XG6YAqKOj3L1g) |

---

## 11. Links Rápidos

| Recurso | Link |
|---------|------|
| Arquitetura | [docs/ARCHITECTURE.md](./ARCHITECTURE.md) |
| Schema do banco | [docs/DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) |
| Regras de negócio | [docs/BUSINESS_RULES.md](./BUSINESS_RULES.md) |
| Fluxos de usuário | [docs/USER_FLOWS.md](./USER_FLOWS.md) |
| Design System | [docs/DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) |
| Changelog | [CHANGELOG.md](../CHANGELOG.md) |
| Backlog | [Google Sheets](https://docs.google.com/spreadsheets/d/108aazpsn2KONMjRnbZ5oAQX19Uh0v3XG6YAqKOj3L1g) |
