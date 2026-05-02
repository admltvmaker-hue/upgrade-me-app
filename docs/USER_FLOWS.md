# Fluxos de Usuário — Meu Upgrade App

> **Última atualização:** Maio 2026  
> Mapeamento dos principais fluxos de navegação e interação do usuário no app.

---

## Índice

1. [Fluxo 1: Cadastro e Onboarding](#1-cadastro-e-onboarding)
2. [Fluxo 2: Login Recorrente](#2-login-recorrente)
3. [Fluxo 3: Cadastrar Hábito](#3-cadastrar-hábito)
4. [Fluxo 4: Dia a Dia — Executar Hábitos](#4-dia-a-dia--executar-hábitos)
5. [Fluxo 5: Dashboard e Evolução](#5-dashboard-e-evolução)
6. [Fluxo 6: Upgrade para Plus (Paywall)](#6-upgrade-para-plus-paywall)
7. [Fluxo 7: Convidar Amigo (Referral)](#7-convidar-amigo-referral)

---

## 1. Cadastro e Onboarding

**Objetivo:** Novos usuários criam conta e definem sua intenção antes de usar o app.

```
[AuthPage — aba "Criar conta"]
        │
        ├── Opção A: Entrar com Google
        │       │
        │       └── [Custom Action: signInWithGoogle]
        │               │
        │               └── Google OAuth → callback
        │
        └── Opção B: Email + Senha
                │
                └── Supabase Auth: Create Account
        │
        ▼
[Trigger Supabase: handle_new_user()]
├── Cria registro em `profiles`
├── Define trial_expires_at = now() + 21 dias
└── Gera referral_code único
        │
        ▼
[OnboardingPage]
│   "A pessoa que estou me tornando é..."
│   [Campo de texto — future_identity_phrase]
│
│   [Botão: Continuar]
│       ├── Supabase Row Update: profiles.future_identity_phrase
│       └── Navigate to → AddHabitPage
        │
        ▼
[AddHabitPage]
│   Cadastrar o primeiro hábito
│   [Botão: Salvar]
│       └── Navigate to → HomePage
        │
        ▼
[HomePage — primeiro acesso]
```

**Estados de erro:**
- Email já cadastrado → exibir mensagem "Este email já possui uma conta. Faça login."
- Falha no Google OAuth → exibir toast de erro e opção de tentar novamente

---

## 2. Login Recorrente

**Objetivo:** Usuário já cadastrado acessa o app.

```
[AuthPage — aba "Entrar"]
        │
        ├── Opção A: Entrar com Google
        │       └── [signInWithGoogle] → Navigate Automatically → HomePage
        │
        └── Opção B: Email + Senha
                │
                ├── [Botão: Entrar]
                │       └── Supabase Auth: Log In → Navigate Automatically → HomePage
                │
                └── [Link: "Esqueceu a senha?"]
                        └── Supabase: Send Reset Password Email
                                └── Toast: "Email de recuperação enviado"
```

**Redirect automático:**
- Se usuário já está logado ao abrir o app → pular AuthPage → ir direto para HomePage

---

## 3. Cadastrar Hábito

**Objetivo:** Usuário cria um novo hábito para acompanhar.

```
[AddHabitPage] ← acessada via: Onboarding, Botão "+" na Home
        │
        ├── Campo: Nome do hábito (obrigatório)
        ├── Campo: Descrição (opcional)
        ├── Seletor: Frequência
        │       ├── Diário
        │       └── Dias específicos → seletor de dias da semana
        ├── TimePicker: Horário ideal
        ├── TimePicker: Horário limite (deadline)
        ├── ChoiceChips: Ciclo (7 / 14 / 21 dias)
        └── Toggle: Hábito Foco ⭐
                └── Se ativo: desativa o hábito foco anterior (se houver)
        │
        ▼
[Botão: Salvar]
        │
        ├── Validação: nome preenchido?
        ├── Validação: usuário Free com 3+ hábitos ativos?
        │       └── SIM → Navigate to → PaywallPage
        │
        └── INSERT em `habits`
                └── Navigate back to → HomePage
```

---

## 4. Dia a Dia — Executar Hábitos

**Objetivo:** Usuário visualiza seus hábitos do dia e marca os concluídos.

```
[HomePage — acesso diário]
        │
        ├── Header: "Hoje — [data]"
        │   └── Pontuação: [score atual] / 100 pts
        │       └── Barra de progresso visual
        │
        ├── Seção: Hábitos Pendentes
        │   └── Ordenação: Hábito Foco ⭐ primeiro → demais por horário ideal
        │       └── Para cada hábito pendente:
        │           ├── Nome do hábito
        │           ├── Horário ideal
        │           ├── [badge ATRASADO] se now() > deadline_time
        │           └── [Checkbox / botão de conclusão]
        │
        └── Seção: Hábitos Concluídos (em verde)
                └── Hábitos já marcados no dia
        │
        ▼
[Usuário toca no check de um hábito]
        │
        ├── Custom Action: calcularPontosHabito()
        │       ├── Verifica is_late (now() vs deadline_time)
        │       ├── Calcula pontos com peso do hábito
        │       └── Aplica multiplicador se is_focus
        │
        ├── INSERT em `habit_logs`
        │       └── { habit_id, user_id, log_date, status, points, is_late }
        │
        ├── UPSERT em `daily_scores`
        │       └── score += pontos calculados
        │
        ├── UPDATE AppState.todayScore
        │
        ├── Hábito sai de "Pendentes" → vai para "Concluídos" (verde)
        │
        └── Pop-up de celebração
                └── "+X pts" | mensagem motivacional
```

---

## 5. Dashboard e Evolução

**Objetivo:** Usuário acompanha sua evolução ao longo do tempo.

```
[DashboardPage] ← acessada via navegação inferior
        │
        ├── Seletor de período: [7 dias] [21 dias] [30 dias]
        │       └── Atualiza AppState.selectedPeriod
        │
        └── Gráfico de barras / linha
                └── Query: daily_scores dos últimos N dias
                        └── Exibe score por dia no período selecionado
```

**Plano Free:** Apenas período de 7 dias disponível. Para 21/30 dias → exibir CTA Plus.

---

## 6. Upgrade para Plus (Paywall)

**Objetivo:** Usuário Free é apresentado ao plano Plus e pode assinar.

**Triggers para exibir PaywallPage:**
- Tentar adicionar o 4º hábito no plano Free
- Tentar acessar Dashboard com período > 7 dias
- Acesso ao histórico completo
- Trial expirado

```
[PaywallPage]
        │
        ├── Proposta de valor: o que o Plus oferece
        ├── Comparativo Free vs Plus
        ├── Preço: R$ 24,90/mês
        │
        ├── [Botão: Assinar Plus]
        │       └── → Checkout (RevenueCat / Stripe / Mercado Pago) ← Roadmap
        │
        └── [Botão: Continuar no Free]
                └── Voltar para a tela anterior
```

---

## 7. Convidar Amigo (Referral)

**Objetivo:** Usuário compartilha link de convite e ganha dias Plus por conversão.

```
[ProfilePage ou tela dedicada de referrals]
        │
        └── Exibe: link de convite personalizado
                "meuupgrade.app/invite/{referral_code}"
        │
        ▼
[Botão: Compartilhar no WhatsApp]
        └── Share API → WhatsApp com link pré-formatado
        │
        ▼
[Amigo recebe o link]
        └── Abre app → cadastro → {referral_code} capturado na URL
                └── profiles.referred_by = referrer_id
        │
        ▼
[Amigo conclui cadastro e ativa trial]
        └── Edge Function: processar-referral()
                ├── Registra conversão em referrals.converted_at
                ├── Calcula bonus_days (21 dias)
                ├── Verifica teto de 90 dias para o referrer
                └── UPDATE profiles.plus_expires_at += 21 dias
        │
        ▼
[Referrer recebe notificação] ← Roadmap
        └── "+21 dias de Plus! Seu amigo aceitou o convite."
```

---

## Mapa de Navegação

```
                    ┌─────────────┐
                    │  AuthPage   │
                    └──────┬──────┘
                           │ (primeiro acesso)
                    ┌──────▼──────────┐
                    │ OnboardingPage  │
                    └──────┬──────────┘
                           │
                    ┌──────▼──────────┐
                    │  AddHabitPage   │◄─────── [Botão "+" na Home]
                    └──────┬──────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
┌───────▼──────┐   ┌───────▼──────┐  ┌───────▼──────┐
│   HomePage   │   │DashboardPage │  │ ProfilePage  │
│  (hábitos    │   │  (evolução)  │  │  (perfil +   │
│   diários)   │   │             │  │   referrals) │
└──────────────┘   └─────────────┘  └─────────────┘
        │
┌───────▼──────────┐
│   PaywallPage    │◄─── (acionada por limites do Free)
│  (upgrade Plus)  │
└──────────────────┘
```

---

*Consulte também: [Business Rules](./BUSINESS_RULES.md) | [Architecture](./ARCHITECTURE.md)*
