# Arquitetura do Sistema — Meu Upgrade App

> **Última atualização:** Maio 2026 | **Versão:** 0.1.0

---

## Visão Geral

O Meu Upgrade App é construído sobre uma arquitetura **BaaS (Backend as a Service)**, utilizando FlutterFlow como camada de UI/lógica no-code e Supabase como backend completo (banco de dados, autenticação, storage e funções serverless).

---

## Diagrama de Arquitetura (C4 — Nível de Contexto)

```
┌────────────────────────────────────────────────────────────────┐
│                        USUÁRIO FINAL                          │
│              (Mobile iOS/Android / Web Browser)               │
└───────────────────────────┬────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│                    CAMADA DE APRESENTAÇÃO                      │
│                                                                │
│   ┌──────────────────────────────────────────────────────┐    │
│   │              FLUTTERFLOW (Flutter/Dart)               │    │
│   │                                                       │    │
│   │  Telas: Auth, Onboarding, Home, AddHabit,            │    │
│   │         Dashboard, Profile, Paywall                   │    │
│   │                                                       │    │
│   │  AppState (estado global):                            │    │
│   │  todayScore, isPlusActive, currentUserPlan,           │    │
│   │  selectedPeriod, currentHabitId, isFocusHabit         │    │
│   │                                                       │    │
│   │  Custom Actions (Dart):                               │    │
│   │  signInWithGoogle, calcularPontosHabito               │    │
│   └──────────────────────┬────────────────────────────────┘    │
│                          │                                     │
│          Supabase Flutter SDK (supabase_flutter)               │
└──────────────────────────┼─────────────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────────────┐
│                        SUPABASE                                │
│                                                                │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │    Auth     │  │  PostgreSQL  │  │       Storage        │  │
│  │             │  │              │  │                      │  │
│  │ Email/Senha │  │ profiles     │  │ Bucket: avatars      │  │
│  │ Google OAuth│  │ habits       │  │ (leitura pública)    │  │
│  │             │  │ habit_logs   │  └──────────────────────┘  │
│  └─────────────┘  │ daily_scores │                            │
│                   │ referrals    │  ┌──────────────────────┐  │
│                   └──────────────┘  │   Edge Functions     │  │
│                                     │                      │  │
│  RLS (Row Level Security)           │ calcularDailyScore   │  │
│  ativo em todas as tabelas          │ processarReferral    │  │
│                                     └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌────────────────────────────────────────────────────────────────┐
│                   SERVIÇOS EXTERNOS (Roadmap)                  │
│                                                                │
│  RevenueCat / Stripe / Mercado Pago  ← Pagamentos             │
│  OneSignal / Firebase                ← Push Notifications      │
└────────────────────────────────────────────────────────────────┘
```

---

## Componentes Principais

### 1. FlutterFlow (Frontend)

**Tipo:** No-code / Low-code  
**Projeto:** `upgrademe-j5arkm`  
**Plataformas:** Android, iOS, Web

#### Telas (Blocos de Produto)

| Bloco | Tela | Status |
|-------|------|--------|
| Auth | AuthPage | ✅ Concluído |
| Onboarding | OnboardingPage | 🔄 Em andamento |
| Hábitos | AddHabitPage | 🔲 Pendente |
| Home | HomePage | 🔲 Pendente |
| Perfil | ProfilePage | 🔲 Pendente |
| Dashboard | DashboardPage | 🔲 Pendente |
| Monetização | PaywallPage (UpgradePage) | 🔲 Pendente |

#### AppState (Estado Global)

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `todayScore` | integer | Pontuação acumulada no dia atual |
| `todayMaxPoints` | integer | Máximo possível no dia |
| `isPlusActive` | boolean | Se o usuário tem Plus ativo |
| `currentUserPlan` | string | `trial` \| `free` \| `plus` |
| `selectedPeriod` | integer | Período selecionado no Dashboard (7/21/30) |
| `isFocusHabit` | boolean | Se o hábito atual é o hábito foco |

#### Custom Actions

| Action | Linguagem | Descrição |
|--------|-----------|-----------|
| `signInWithGoogle` | Dart | OAuthProvider.google + redirectTo |
| `calcularPontosHabito` | Dart | Lógica de pontuação (100% / 50% / 0%) |

---

### 2. Supabase (Backend)

**Projeto:** Dashboard Supabase  
**Deep Link:** `io.supabase.upgrademe://login-callback`

#### Tabelas

Consulte [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) para o schema completo.

| Tabela | Descrição | RLS |
|--------|-----------|-----|
| `profiles` | Dados do usuário, plano, trial, referral | ✅ |
| `habits` | Hábitos cadastrados pelo usuário | ✅ |
| `habit_logs` | Registro diário de execução de hábitos | ✅ |
| `daily_scores` | Pontuação diária consolidada | ✅ |
| `referrals` | Sistema de indicação entre usuários | ✅ |

#### Edge Functions (Planejadas)

| Função | Trigger | Descrição |
|--------|---------|-----------|
| `calcular-daily-scores` | Scheduled / On-demand | Consolida pontuação do dia em `daily_scores` |
| `processar-referral` | On conversion | Valida indicação e concede dias Plus |

---

## Fluxo de Dados Principal

### Marcar hábito como concluído

```
Usuário clica no check do hábito
        │
        ▼
Custom Action: calcularPontosHabito()
├── Verifica horário atual vs deadline_time
├── Se no prazo → pontos = base_points × 1.0
├── Se atrasado → pontos = base_points × 0.5
└── Se hábito foco (is_focus=true) → pontos × 2
        │
        ▼
INSERT em habit_logs
{ habit_id, user_id, log_date, status='done', points, is_late }
        │
        ▼
UPDATE em daily_scores (UPSERT)
{ user_id, score_date, score += points }
        │
        ▼
UPDATE AppState.todayScore
        │
        ▼
Pop-up de celebração com pontos ganhos
```

---

## Decisões de Arquitetura

### Por que FlutterFlow + Supabase?

| Fator | Justificativa |
|-------|--------------|
| **Velocidade de entrega** | FlutterFlow permite construir telas e lógicas sem escrever Flutter do zero |
| **Low-code acessível** | A fundadora pode executar partes sem precisar de dev |
| **Backend completo** | Supabase oferece DB, Auth, Storage e Edge Functions num único serviço |
| **Escalabilidade** | Supabase roda sobre PostgreSQL — escala para produção |
| **Custo MVP** | Free tier de ambos cobre fase de validação |

### RLS (Row Level Security)

Todas as tabelas usam RLS no Supabase. Política padrão:
- Usuário só pode ler/escrever seus próprios registros (`user_id = auth.uid()`)
- Exceção: `referrals` permite leitura para validar convites

### Escalabilidade Futura

Quando o volume de usuários crescer:
1. **Upgrade do plano Supabase** (Free → Pro)
2. **Índices de performance** em `habits.user_id` e `habit_logs.log_date`
3. **Edge Functions** para calcular scores assincronamente (evitar sobrecarga no cliente)
4. **CDN para avatars** se volume de storage crescer

---

## Variáveis de Ambiente e Segredos

> ⚠️ **NUNCA versionar** `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GOOGLE_CLIENT_ID` ou qualquer chave no repositório.

No FlutterFlow, as chaves são gerenciadas diretamente na plataforma (Settings > Supabase).

Para desenvolvimento local (se o código for exportado):
```bash
# Criar arquivo .env (nunca commitar)
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJ...
```

---

*Consulte também: [Database Schema](./DATABASE_SCHEMA.md) | [Business Rules](./BUSINESS_RULES.md) | [Dev Guide](./DEV_GUIDE.md)*
