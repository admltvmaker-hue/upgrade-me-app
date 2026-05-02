# Regras de Negócio — Meu Upgrade App

> **Última atualização:** Maio 2026  
> Este documento é a referência autoritativa para todas as regras que governam o comportamento do app. Qualquer mudança de regra deve ser refletida aqui **antes** de ser implementada.

---

## 1. Sistema de Hábitos

### 1.1 Cadastro de Hábitos

| Regra | Descrição |
|-------|-----------|
| **RN-H01** | Plano Free: máximo de **3 hábitos ativos** por usuário |
| **RN-H02** | Plano Plus: hábitos ativos **ilimitados** |
| **RN-H03** | Ao tentar adicionar o 4º hábito no plano Free, exibir **PaywallPage** |
| **RN-H04** | Hábitos podem ser desativados sem serem deletados (`is_active = false`) |
| **RN-H05** | Hábitos desativados não aparecem na Home nem contam na pontuação |

### 1.2 Frequência

| Regra | Descrição |
|-------|-----------|
| **RN-H06** | Frequência: `daily` (todos os dias) ou `specific_days` (dias específicos) |
| **RN-H07** | Para `specific_days`, o campo `specific_days[]` armazena os dias como inteiros: `0`=Domingo, `1`=Segunda ... `6`=Sábado |
| **RN-H08** | Para hábitos de dia inteiro (sem `deadline_time`), o limite padrão é `23:59` |

### 1.3 Ciclos

| Regra | Descrição |
|-------|-----------|
| **RN-H09** | Ciclo pode ser de **7, 14 ou 21 dias** |
| **RN-H10** | Se `repeat_cycle = true`, o ciclo reinicia automaticamente ao término |
| **RN-H11** | Ciclo padrão: 21 dias |

### 1.4 Hábito Foco ⭐

| Regra | Descrição |
|-------|-----------|
| **RN-H12** | Cada usuário tem **exatamente 1 hábito foco** ativo por vez |
| **RN-H13** | Ao definir um novo hábito como foco, o anterior perde automaticamente o status de foco |
| **RN-H14** | O hábito foco é exibido no **topo da lista**, com ícone ⭐ e negrito |
| **RN-H15** | O hábito foco recebe **peso dobrado** na pontuação (multiplicador ×2) |
| **RN-H16** | O campo `is_focus` na tabela `habits` controla este estado |

---

## 2. Sistema de Pontuação

### 2.1 Cálculo de Pontos por Hábito

```
PARA CADA HÁBITO:

  Pontos base = proporção do hábito no máximo diário
  
  SE concluído no prazo (antes ou igual ao deadline_time):
    pontos = pontos_base × 1.0  (100% dos pontos)
  
  SE concluído atrasado (após o deadline_time):
    pontos = pontos_base × 0.5  (50% dos pontos)
  
  SE não concluído:
    pontos = 0
  
  SE is_focus = true:
    pontos = pontos × 2  (hábito foco vale o dobro)
```

### 2.2 Pontuação Máxima Diária

| Regra | Descrição |
|-------|-----------|
| **RN-P01** | A pontuação máxima diária é de **100 pontos** |
| **RN-P02** | Os pontos são distribuídos igualmente entre os hábitos do dia, com o hábito foco valendo o dobro |
| **RN-P03** | Exemplo: 4 hábitos (1 foco + 3 normais) → foco vale ~2/6 dos 100pts, cada normal vale ~1/6 |
| **RN-P04** | A pontuação exibida na Home é acumulada em tempo real |

### 2.3 Custom Action: `calcularPontosHabito`

Lógica em Dart a ser implementada no FlutterFlow:

```dart
double calcularPontosHabito({
  required bool isConcluido,
  required bool isAtrasado,
  required bool isFocus,
  required int totalHabitosHoje,
  required int focusCount, // sempre 0 ou 1
}) {
  if (!isConcluido) return 0.0;

  // Calcular peso total (foco = 2, normal = 1)
  final pesoTotal = totalHabitosHoje - focusCount + (focusCount * 2);
  final pesoHabito = isFocus ? 2 : 1;
  final pontosBase = (100.0 / pesoTotal) * pesoHabito;

  return isAtrasado ? pontosBase * 0.5 : pontosBase;
}
```

### 2.4 Persistência da Pontuação

| Regra | Descrição |
|-------|-----------|
| **RN-P05** | Ao marcar hábito como concluído: INSERT em `habit_logs` com `status`, `points` e `is_late` |
| **RN-P06** | Ao marcar hábito como concluído: UPSERT em `daily_scores` somando os pontos |
| **RN-P07** | O campo `max_possible` em `daily_scores` reflete o máximo que era possível naquele dia |

---

## 3. Planos e Acesso

### 3.1 Plano Free

| Regra | Descrição |
|-------|-----------|
| **RN-PL01** | Máximo de 3 hábitos ativos |
| **RN-PL02** | Histórico limitado (apenas 7 dias no Dashboard) |
| **RN-PL03** | Gráficos básicos |

### 3.2 Plano Plus

| Regra | Descrição |
|-------|-----------|
| **RN-PL04** | Hábitos ilimitados |
| **RN-PL05** | Histórico completo |
| **RN-PL06** | Gráficos avançados (7, 21, 30 dias) |
| **RN-PL07** | Desafios e recursos futuros |
| **RN-PL08** | Preço: R$ 24,90/mês (inicial) → R$ 29,90/mês (futuro) |

### 3.3 Determinação do Plano Ativo

```
VERIFICAR PLANO DO USUÁRIO:

  SE plus_expires_at IS NOT NULL AND plus_expires_at > now():
    plano = 'plus'  ← Plus ativo por pagamento ou referral
  
  SENÃO SE trial_expires_at > now():
    plano = 'trial'  ← Trial ativo (comporta como Plus)
  
  SENÃO:
    plano = 'free'  ← Trial expirado, sem Plus pago
```

---

## 4. Trial de 21 Dias

| Regra | Descrição |
|-------|-----------|
| **RN-T01** | Todo novo usuário recebe **21 dias de acesso Plus** automaticamente |
| **RN-T02** | O campo `trial_expires_at` é preenchido com `now() + 21 days` no trigger de criação de perfil |
| **RN-T03** | Durante o trial, o usuário tem acesso a todos os recursos Plus |
| **RN-T04** | Ao expirar o trial sem assinatura, o plano cai para `free` |
| **RN-T05** | O app deve exibir contagem regressiva dos dias restantes de trial no ProfilePage |

---

## 5. Sistema de Referrals

### 5.1 Geração do Link de Convite

| Regra | Descrição |
|-------|-----------|
| **RN-R01** | Cada usuário tem um `referral_code` único gerado no cadastro |
| **RN-R02** | O link de convite segue o padrão: `https://meuupgrade.app/invite/{referral_code}` |
| **RN-R03** | O link pode ser compartilhado via WhatsApp e outras redes |

### 5.2 Conversão de Referral

| Regra | Descrição |
|-------|-----------|
| **RN-R04** | Um referral é contabilizado quando o convidado **completa o cadastro e ativa o trial** |
| **RN-R05** | Ao converter, o **quem indicou** recebe **+21 dias** em `plus_expires_at` |
| **RN-R06** | O limite máximo de extensão por referrals é **90 dias** |
| **RN-R07** | O campo `referred_by` em `profiles` registra quem indicou o novo usuário |
| **RN-R08** | A Edge Function `processar-referral` valida e aplica o bônus |

### 5.3 Regras Beta vs Pós-Beta

| Fase | Dias por referral | Teto |
|------|------------------|------|
| Beta (atual) | 21 dias | 90 dias |
| Pós-beta | A definir (ex: 7 dias) | A definir |

> ⚠️ Esta regra pode ser ajustada após validação do beta. Atualizar aqui quando decidido.

---

## 6. Visualização na Home

| Regra | Descrição |
|-------|-----------|
| **RN-UI01** | Hábitos pendentes: listados em ordem de horário (mais cedo primeiro) |
| **RN-UI02** | Hábito foco sempre aparece no **topo**, independente do horário |
| **RN-UI03** | Badge **"ATRASADO"** exibido quando `now() > deadline_time` e o hábito não foi concluído |
| **RN-UI04** | Ao concluir um hábito: sai da lista de pendentes e vai para seção "Concluídos" (em verde) |
| **RN-UI05** | Header da Home exibe: pontos do dia atual e barra de progresso (ex: 35/100 pts) |

---

## 7. Perfil do Usuário

| Regra | Descrição |
|-------|-----------|
| **RN-PR01** | A frase de identidade ("A pessoa que estou me tornando é...") é definida no Onboarding e editável no Perfil |
| **RN-PR02** | A nota geral no Perfil é a média de `daily_scores.score` dos últimos 30 dias |
| **RN-PR03** | O Perfil exibe o plano atual e os dias restantes de trial/Plus |

---

## 8. Onboarding

| Regra | Descrição |
|-------|-----------|
| **RN-ON01** | Após o cadastro, o usuário é redirecionado para a **OnboardingPage** (não para a Home diretamente) |
| **RN-ON02** | O Onboarding solicita a frase de identidade pessoal |
| **RN-ON03** | Ao confirmar a frase, o usuário é redirecionado para a **AddHabitPage** (para cadastrar o primeiro hábito) |
| **RN-ON04** | O campo `future_identity_phrase` em `profiles` é atualizado via Supabase Row Update |
| **RN-ON05** | O Onboarding é executado **apenas uma vez** — se já tiver frase salva, pular direto para Home |

---

## 9. Glossário

| Termo | Definição |
|-------|-----------|
| **Hábito Foco** | O hábito mais importante do usuário, com peso ×2 e destaque visual ⭐ |
| **Ciclo** | Período de acompanhamento de um hábito (7, 14 ou 21 dias) |
| **Trial** | Período de 21 dias com acesso Plus gratuito para novos usuários |
| **Referral** | Indicação de um usuário para outro, que gera bônus em dias Plus |
| **Pontuação diária** | Score de 0 a 100 pontos calculado com base nos hábitos do dia |
| **Hábito atrasado** | Hábito marcado como concluído após o `deadline_time` |
| **Paywall** | Tela que convida o usuário a assinar o Plus quando atinge o limite do plano Free |
