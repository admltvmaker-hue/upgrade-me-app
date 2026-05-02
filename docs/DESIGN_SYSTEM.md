# Design System — Meu Upgrade App

> **Última atualização:** Maio 2026  
> Referência de design para consistência visual em todo o app. Usado por designers, desenvolvedores e agentes de IA.

---

## 1. Identidade Visual

### Tema
**BoldVoice Dark** — escuro, moderno, energético e aspiracional.

O app deve parecer um ambiente de evolução, não uma planilha. A estética combina praticidade com desejo: bonito o suficiente para querer usar, limpo o suficiente para não cansar.

---

## 2. Paleta de Cores

### Cores Principais

| Nome | Hex | Uso |
|------|-----|-----|
| **Primary** | `#5B5FEF` | Botões principais, acentos, progresso, hábito foco |
| **Secondary** | `#FF2D7E` | Destaques, CTAs secundários, pontuações, celebrações |
| **Background** | `#0D0D0D` | Fundo principal do app (dark) |
| **Surface** | `#1A1A1A` | Cards, modais, drawers |
| **Surface Elevated** | `#242424` | Cards elevados, inputs |

### Cores de Estado

| Nome | Hex | Uso |
|------|-----|-----|
| **Success** | `#22C55E` | Hábitos concluídos, confirmações positivas |
| **Warning** | `#F59E0B` | Badge "ATRASADO", alertas não críticos |
| **Error** | `#EF4444` | Erros, validações, hábitos não concluídos |
| **Muted** | `#6B7280` | Texto secundário, placeholders, desabilitados |

### Cores de Texto

| Nome | Hex | Uso |
|------|-----|-----|
| **Text Primary** | `#FFFFFF` | Títulos, corpo principal |
| **Text Secondary** | `#A1A1AA` | Subtítulos, metadados |
| **Text Disabled** | `#52525B` | Elementos desabilitados |

### Cores dos Pilares

| Pilar | Hex | Emoji |
|-------|-----|-------|
| **Físico** | `#22C55E` | 💪 |
| **Mental** | `#8B5CF6` | 🧠 |
| **Financeiro** | `#F59E0B` | 💰 |

---

## 3. Tipografia

### Família: Inter Tight

| Estilo | Peso | Tamanho | Uso |
|--------|------|---------|-----|
| **Display** | Bold (700) | 32px | Headlines de telas principais |
| **H1** | SemiBold (600) | 24px | Títulos de seção |
| **H2** | SemiBold (600) | 20px | Subtítulos, nome de hábitos |
| **H3** | Medium (500) | 18px | Labels importantes |
| **Body** | Regular (400) | 16px | Texto corrido, descrições |
| **Caption** | Regular (400) | 14px | Metadados, horários, badges |
| **Label** | Medium (500) | 12px | Tags, chips, labels pequenos |

### Hierarquia em Cards de Hábito

```
[H2 — Nome do hábito]          → Inter Tight SemiBold 20px #FFFFFF
[Caption — Horário ideal]       → Inter Tight Regular 14px #A1A1AA
[Badge — ATRASADO]             → Inter Tight Medium 12px #F59E0B
```

---

## 4. Espaçamento e Grid

### Escala de Espaçamento (base 4px)

| Token | Valor | Uso |
|-------|-------|-----|
| `xs` | 4px | Espaço interno mínimo (ícones, tags) |
| `sm` | 8px | Espaço entre elementos relacionados |
| `md` | 16px | Padding padrão de cards e containers |
| `lg` | 24px | Espaço entre seções |
| `xl` | 32px | Margem de tela (padding horizontal) |
| `2xl` | 48px | Separação entre blocos maiores |

### Padding de Tela
- **Horizontal:** 16px (lados esquerdo e direito)
- **Vertical topo:** 24px (abaixo do AppBar)
- **Vertical base:** 80px (acima da BottomNavBar)

---

## 5. Componentes

### 5.1 Card de Hábito (Pendente)

```
┌─────────────────────────────────────────────┐
│ [⭐ se foco]  Nome do Hábito                │  ← H2, branco
│               🕐 07:30  │  ⏰ Limite: 10:00  │  ← Caption, cinza
│                                              │
│                                  [ CHECK ○ ] │  ← botão de conclusão
└─────────────────────────────────────────────┘
```
- Background: `Surface` `#1A1A1A`
- Border radius: 12px
- Padding: 16px
- Se atrasado: borda esquerda laranja `#F59E0B` + badge "ATRASADO"
- Se foco: borda esquerda primary `#5B5FEF` + ícone ⭐

### 5.2 Card de Hábito (Concluído)

```
┌─────────────────────────────────────────────┐
│ ✅  Nome do Hábito                          │  ← texto com risca ou esmaecido
│     🕐 07:30  │  +12 pts                    │  ← pontos ganhos em verde
└─────────────────────────────────────────────┘
```
- Background: `Surface` com opacidade 60%
- Ícone check: `Success` `#22C55E`
- Pontos: `Success` `#22C55E`

### 5.3 Header de Pontuação (HomePage)

```
┌─────────────────────────────────────────────┐
│  Hoje, 02 de maio                           │  ← Caption, cinza
│  35 / 100 pts          🔥 3 dias seguidos   │  ← H1, branco
│  ████████░░░░░░░░░░░░  (35%)                │  ← barra Primary
└─────────────────────────────────────────────┘
```

### 5.4 Botão Principal

- Background: `Primary` `#5B5FEF`
- Texto: branco, Inter Tight SemiBold 16px
- Height: 52px
- Border radius: 12px
- Padding horizontal: 24px
- Estado desabilitado: opacidade 40%

### 5.5 Botão Secundário

- Background: transparente
- Border: 1.5px `Primary` `#5B5FEF`
- Texto: `Primary` `#5B5FEF`, Inter Tight SemiBold 16px
- Demais: igual ao botão principal

### 5.6 Badge / Chip

```
[ATRASADO]  → fundo #F59E0B20, texto #F59E0B, border-radius 6px, 12px
[⭐ FOCO]   → fundo #5B5FEF20, texto #5B5FEF, border-radius 6px, 12px
[PLUS]      → fundo #FF2D7E20, texto #FF2D7E, border-radius 6px, 12px
[FREE]      → fundo #6B728020, texto #6B7280, border-radius 6px, 12px
```

### 5.7 Input de Texto

- Background: `Surface Elevated` `#242424`
- Border: 1px `#3F3F46` (inativo) / `Primary` (foco)
- Border radius: 10px
- Padding: 14px 16px
- Texto: `#FFFFFF`, Inter Tight Regular 16px
- Placeholder: `#6B7280`

### 5.8 BottomNavigationBar

- Background: `#141414` + blur
- Ícones ativos: `Primary` `#5B5FEF`
- Ícones inativos: `#52525B`
- Label: Inter Tight Medium 11px

Tabs:
1. 🏠 Hoje (HomePage)
2. 📊 Progresso (DashboardPage)
3. ➕ Adicionar (AddHabitPage) — botão central destacado
4. 👤 Perfil (ProfilePage)

---

## 6. Iconografia

- Biblioteca recomendada: **Material Icons** (disponível nativamente no Flutter)
- Estilo: Outlined para navegação, Filled para estados ativos
- Tamanho padrão: 24px
- Cor: herda do contexto (ativo/inativo/destaque)

### Ícones Principais

| Elemento | Ícone |
|----------|-------|
| Hábito foco | `star` / `star_border` |
| Concluído | `check_circle` |
| Atrasado | `schedule` |
| Pontuação | `bolt` ou `local_fire_department` |
| Dashboard | `bar_chart` |
| Perfil | `person` |
| Adicionar | `add_circle` |
| Configurações | `settings` |
| Compartilhar | `share` |
| Plus / Premium | `workspace_premium` |

---

## 7. Animações e Micro-interações

> **Roadmap (P3):** Implementar após MVP funcional.

| Interação | Animação |
|-----------|----------|
| Marcar hábito como concluído | Check animado + partículas de pontos |
| Pop-up de pontos ganhos | Slide up + fade + bounce nos pontos |
| Transição entre telas | Fade ou slide horizontal suave (200ms) |
| Barra de progresso | Animação de preenchimento ao atualizar score |
| Loading de listas | Shimmer effect (skeleton loading) |

---

## 8. Empty States

Todo empty state deve ter:
1. Ícone ilustrativo (large, 64px, cor muted)
2. Título claro e humano
3. Subtítulo com ação sugerida
4. Botão CTA (quando aplicável)

| Situação | Título | Subtítulo |
|----------|--------|-----------|
| Nenhum hábito cadastrado | "Seu upgrade começa aqui" | "Adicione seu primeiro hábito e comece a acumular pontos." |
| Nenhum hábito hoje | "Nenhum hábito para hoje" | "Todos os hábitos de hoje foram concluídos!" |
| Sem histórico de score | "Ainda sem histórico" | "Complete hábitos para ver sua evolução aqui." |
| Erro de rede | "Sem conexão" | "Verifique sua internet e tente novamente." |

---

## 9. Tom Visual (o que evitar)

❌ Excesso de rosa clichê  
❌ Visual infantilizado / gamificação com cara de jogo infantil  
❌ Aparência corporativa fria  
❌ Poluição visual / excesso de informação na mesma tela  
❌ Gradientes excessivos ou efeitos de vidro (glassmorphism) sem propósito  

✅ Escuro, limpo, moderno  
✅ Cada tela com uma ação principal clara  
✅ Cores como guia, não como decoração  
✅ Espaço em branco como elemento de design  
