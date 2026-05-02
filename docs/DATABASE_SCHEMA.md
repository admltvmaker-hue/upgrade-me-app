# Database Schema — Meu Upgrade App

> **Banco de dados:** Supabase (PostgreSQL)  
> **Última atualização:** Maio 2026  
> **Status:** 5 tabelas criadas e com RLS ativo

---

## Visão Geral das Tabelas

```
auth.users (Supabase Auth — gerenciado automaticamente)
     │
     │ trigger: cria profile automaticamente no cadastro
     ▼
profiles          ← dados do usuário, plano, trial, referral
     │
     ├──< habits              ← hábitos do usuário
     │        │
     │        └──< habit_logs ← registro diário de execução
     │
     ├──< daily_scores        ← pontuação diária consolidada
     │
     └──< referrals           ← sistema de indicação
```

---

## Tabela: `profiles`

Criada automaticamente via trigger quando um usuário se cadastra no Supabase Auth.

| Campo | Tipo | Constraints | Descrição |
|-------|------|-------------|-----------|
| `id` | `uuid` | PK, FK `auth.users.id` | Criado pelo trigger automático |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | Data de criação |
| `email` | `text` | — | Email do usuário |
| `full_name` | `text` | — | Nome completo |
| `avatar_url` | `text` | — | URL da foto no bucket `avatars` |
| `future_identity_phrase` | `text` | — | ⚠️ Frase do Onboarding: "A pessoa que estou me tornando é..." — **verificar se o campo existe** |
| `plan` | `text` | DEFAULT `'trial'` | Valores: `trial` \| `free` \| `plus` |
| `trial_expires_at` | `timestamptz` | — | Criado com `now() + 21 days` pelo trigger |
| `plus_expires_at` | `timestamptz` | NULLABLE | `null` = sem Plus ativo |
| `referral_code` | `text` | UNIQUE | Código único gerado para convites |
| `referred_by` | `uuid` | NULLABLE, FK `profiles.id` | ID de quem indicou este usuário |

### RLS Policies
```sql
-- Usuário lê e edita apenas o próprio perfil
CREATE POLICY "Users can view own profile" ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = id);
```

### Trigger Automático (criação de perfil)
```sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name, avatar_url, trial_expires_at, referral_code)
  VALUES (
    NEW.id,
    NEW.email,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url',
    now() + interval '21 days',
    generate_referral_code()  -- função auxiliar a implementar
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

---

## Tabela: `habits`

| Campo | Tipo | Constraints | Descrição |
|-------|------|-------------|-----------|
| `id` | `uuid` | PK, DEFAULT `gen_random_uuid()` | — |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | — |
| `user_id` | `uuid` | FK `profiles.id`, NOT NULL | Dono do hábito |
| `name` | `text` | NOT NULL | Nome do hábito |
| `description` | `text` | NULLABLE | Descrição opcional |
| `frequency` | `text` | NOT NULL | `daily` \| `specific_days` |
| `specific_days` | `int[]` | NULLABLE | Ex: `[1,3,5]` = segunda, quarta, sexta (0=dom, 6=sab) |
| `ideal_time` | `time` | NULLABLE | Horário ideal para executar |
| `deadline_time` | `time` | NULLABLE | Horário limite (após = badge ATRASADO) |
| `cycle_days` | `int` | DEFAULT `21` | Duração do ciclo: 7, 14 ou 21 dias |
| `repeat_cycle` | `boolean` | DEFAULT `true` | Repetir automaticamente após concluir ciclo |
| `is_focus` | `boolean` | DEFAULT `false` | Hábito foco ⭐ (apenas 1 por usuário) |
| `is_active` | `boolean` | DEFAULT `true` | Desativar sem deletar |

### Índices Recomendados
```sql
CREATE INDEX idx_habits_user_id ON habits(user_id);
CREATE INDEX idx_habits_user_active ON habits(user_id, is_active);
```

### RLS Policies
```sql
CREATE POLICY "Users can manage own habits" ON habits
  FOR ALL USING (auth.uid() = user_id);
```

### Regra: apenas 1 hábito foco por usuário
Validar no FlutterFlow (Custom Action) ou via trigger:
```sql
CREATE OR REPLACE FUNCTION check_single_focus_habit()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.is_focus = true THEN
    UPDATE habits SET is_focus = false
    WHERE user_id = NEW.user_id AND id != NEW.id;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Tabela: `habit_logs`

Registro de cada vez que um hábito foi (ou não) executado em um dia específico.

| Campo | Tipo | Constraints | Descrição |
|-------|------|-------------|-----------|
| `id` | `uuid` | PK, DEFAULT `gen_random_uuid()` | — |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | — |
| `habit_id` | `uuid` | FK `habits.id`, NOT NULL | Qual hábito |
| `user_id` | `uuid` | FK `profiles.id`, NOT NULL | Para queries diretas por usuário |
| `log_date` | `date` | NOT NULL | Data de execução |
| `status` | `text` | NOT NULL | `done` \| `missed` \| `late` |
| `points` | `float` | DEFAULT `0` | Pontos calculados para este registro |
| `is_late` | `boolean` | DEFAULT `false` | `true` se marcado após `deadline_time` |

### Índices Recomendados
```sql
CREATE INDEX idx_habit_logs_user_date ON habit_logs(user_id, log_date);
CREATE INDEX idx_habit_logs_habit_date ON habit_logs(habit_id, log_date);
```

### RLS Policies
```sql
CREATE POLICY "Users can manage own habit logs" ON habit_logs
  FOR ALL USING (auth.uid() = user_id);
```

---

## Tabela: `daily_scores`

Pontuação diária consolidada por usuário. Um registro por usuário por dia.

| Campo | Tipo | Constraints | Descrição |
|-------|------|-------------|-----------|
| `id` | `uuid` | PK, DEFAULT `gen_random_uuid()` | — |
| `user_id` | `uuid` | FK `profiles.id`, NOT NULL | — |
| `score_date` | `date` | NOT NULL | Data da pontuação |
| `score` | `float` | DEFAULT `0` | Pontuação total do dia (0–100) |
| `max_possible` | `float` | DEFAULT `100` | Máximo possível naquele dia |
| — | — | UNIQUE(`user_id`, `score_date`) | Um registro por usuário por dia |

### Índices Recomendados
```sql
CREATE INDEX idx_daily_scores_user_date ON daily_scores(user_id, score_date DESC);
```

### RLS Policies
```sql
CREATE POLICY "Users can manage own scores" ON daily_scores
  FOR ALL USING (auth.uid() = user_id);
```

### Query: Pontuação dos últimos 30 dias
```sql
SELECT score_date, score, max_possible
FROM daily_scores
WHERE user_id = auth.uid()
  AND score_date >= current_date - interval '30 days'
ORDER BY score_date ASC;
```

---

## Tabela: `referrals`

Sistema de indicação entre usuários.

| Campo | Tipo | Constraints | Descrição |
|-------|------|-------------|-----------|
| `id` | `uuid` | PK, DEFAULT `gen_random_uuid()` | — |
| `created_at` | `timestamptz` | NOT NULL, DEFAULT `now()` | — |
| `referrer_id` | `uuid` | FK `profiles.id`, NOT NULL | Quem indicou |
| `referred_id` | `uuid` | FK `profiles.id`, NOT NULL | Quem foi indicado |
| `converted_at` | `timestamptz` | NULLABLE | Quando o indicado virou Plus (ativou trial) |
| `bonus_days_granted` | `int` | DEFAULT `0` | Dias concedidos ao referrer (21 por conversão) |

### RLS Policies
```sql
-- Referrer pode ver suas indicações
CREATE POLICY "Users can view own referrals" ON referrals
  FOR SELECT USING (auth.uid() = referrer_id OR auth.uid() = referred_id);
```

---

## Storage

### Bucket: `avatars`

| Propriedade | Valor |
|-------------|-------|
| Nome | `avatars` |
| Acesso | Público (leitura) |
| Política de upload | Apenas o próprio usuário pode fazer upload |
| Estrutura de path | `avatars/{user_id}/avatar.{ext}` |

```sql
-- Policy de upload
CREATE POLICY "Users can upload own avatar" ON storage.objects
  FOR INSERT WITH CHECK (
    bucket_id = 'avatars' AND
    auth.uid()::text = (storage.foldername(name))[1]
  );
```

---

## DDL Completo (exportar do Supabase)

Para exportar o DDL atual do banco:
1. Acesse o Supabase Dashboard
2. Vá em **Database → Backups** ou use o SQL Editor
3. Execute: `pg_dump --schema-only` ou copie via interface

> **Pendente (tarefa #21 do backlog):** Exportar DDL completo e salvar aqui como `docs/schema.sql`

---

## Anotações Importantes para o Desenvolvedor

> ⚠️ **`future_identity_phrase` em `profiles`:** Verificar se este campo já existe na tabela. Se não existir, adicionar via migration antes de implementar a OnboardingPage.

```sql
-- Migration para adicionar campo (se necessário)
ALTER TABLE profiles
ADD COLUMN IF NOT EXISTS future_identity_phrase text;
```

> ⚠️ **Limite de hábitos no plano free:** A validação do limite de 3 hábitos deve acontecer tanto no FlutterFlow (UX) quanto pode ter um check na RLS ou Edge Function para evitar bypass.

> ⚠️ **Deep Link OAuth Mobile:** Configurar `io.supabase.upgrademe://login-callback` no Supabase Auth e nos manifests Android/iOS antes de testar login social no mobile.
