# Design System & Especificação Visual — VFX Tracker

> Documento de referência para manter consistência visual, tipográfica, de layout e de interação em futuras alterações no **VFX Tracker — Árvore de Habilidades** ([`index.html`](index.html) e [`favicon.svg`](favicon.svg)).

---

## 1. Visão Geral e Princípios Visuais

- **Estilo:** Material UI Dark Theme adaptado com estética RPG *skill tree*.
- **Atmosfera:** Superfícies escuras em tons de cinza-azulado/grafite (`#121216` → `#1E1E26` → `#262632`), bordas sutis (`#2E2E3A`) e acentos luminosos em **violeta → rosa** (`#9D6BFF` → `#EC4899` → `#F472B6`).
- **Stack visual:**
  - **Tailwind CSS** via Play CDN (`https://cdn.tailwindcss.com`) com tema customizado em `tailwind.config`.
  - **Font Awesome 6.5.1** (`fa-solid`, `fa-regular`, `fa-brands`).
  - **Google Fonts:** `Roboto` (pesos `400`, `500`, `600`, `700`).
  - **Arquitetura:** arquivo único (`index.html`), estilos customizados no `<style>` do `<head>`.
- **Idioma da UI:** Português (`pt-BR`).
- **Escala 4K:** toda tipografia e dimensões críticas devem usar **`rem`** (nunca `px` fixo), pois o app permite ajustar `html { font-size }` entre `85%` e `160%`.

---

## 2. Tokens de Cor

### 2.1 Paleta Principal (`tailwind.config`)

| Token Tailwind | Hex | Uso principal |
| :--- | :--- | :--- |
| `muiBg` | `#121216` | Fundo da página (`body`), inputs, sub-cards internos, trilho de barras de progresso e track do scrollbar |
| `muiPaper` | `#1E1E26` | Superfície elevada principal (`.mui-paper`), cards, drawer, modais, botões secundários |
| `muiPaperAlt` | `#262632` | Superfície terciária, badges neutros, hover de itens internos, borda de nós bloqueados |
| `muiBorder` | `#2E2E3A` | Bordas padrão, divisores (`hr`), trilhas do rail lateral, thumb do scrollbar |
| `muiViolet` | `#9D6BFF` | Acento primário secundário, estado **Em Progresso**, hover de controles, ícones de destaque, sincronizando |
| `muiPink` | `#F472B6` | Acento primário claro, foco de inputs, aba ativa, texto de destaque, toast de sucesso |
| `muiPinkStrong` | `#EC4899` | Acento primário forte, CTAs, badge sólido **Concluído**, `accent-color` de checkboxes e slider |
| `muiText` | `#F3F4F6` | Texto principal e títulos |
| `muiMuted` | `#9CA3AF` | Texto secundário, rótulos, placeholders, ícones inativos |

### 2.2 Cores Auxiliares (Hardcoded no CSS/JS/SVG)

| Hex | Onde é usado |
| :--- | :--- |
| `#18181F/95` | Fundo da `header` (App Bar) com `backdrop-blur-md` |
| `#17171E` | Fundo de nó `.node-locked` |
| `#242430` | Fundo hover de `.node-completed` |
| `#252532` | Fundo hover de `.node-available` |
| `#3E3E52` | Borda padrão de `.node-available` e conectores SVG inativos (`rgba(62,62,82,0.6)`) |
| `#3A3A4A` | Borda hover de `.node-locked` |
| `#241A24` | Fundo do toast `success` |
| `#2A181C` | Fundo do toast `error` |
| `#221E2E` / `#1A1822` | Gradiente de fundo do `favicon.svg` |

### 2.3 Gradientes

| Classe / ID | Definição | Uso |
| :--- | :--- | :--- |
| `.mui-gradient-bar` | `linear-gradient(90deg, #9D6BFF 0%, #EC4899 60%, #F472B6 100%)` | Barras de progresso e botões CTA principais |
| `.mui-gradient-vertical` | `linear-gradient(180deg, #2E2E3A 0%, #9D6BFF 55%, #EC4899 100%)` | Utilitário vertical disponível (definido no `<style>`) |
| `#gradActiveLink` (SVG) | `#9D6BFF` → `#F472B6` (`x1="0%" y1="100%" x2="100%" y2="0%"`) | Conectores ativos entre habilidades na árvore |
| Ícone da marca (Header / Modais) | `bg-gradient-to-br from-muiViolet/25 to-muiPinkStrong/25 border border-muiViolet/50` | Container do escudo/engrenagem/nuvem |

### 2.4 Cores Semânticas de Status

#### Estados dos Nós da Árvore

| Estado | Classe | Borda | Fundo | Glow / Opacidade | Chip |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Concluído** | `.node-completed` | `rgba(244,114,182,0.55)` (hover `#F472B6`) | `linear-gradient(145deg, rgba(244,114,182,0.08), #1E1E26)` | — | `bg-muiPinkStrong text-white` |
| **Em Progresso** | `.node-in_progress` | `#9D6BFF` (hover `#F472B6`) | `linear-gradient(145deg, rgba(157,107,255,0.12), #1E1E26)` | `0 0 0 1px rgba(157,107,255,0.35), 0 0 22px rgba(157,107,255,0.22)` | `bg-muiViolet/25 text-muiViolet border-muiViolet/40` |
| **Disponível** | `.node-available` | `#3E3E52` (hover `#9D6BFF`) | `#1E1E26` (hover `#252532`) | — | Texto `text-muiMuted` (sem pill) |
| **Bloqueado** | `.node-locked` | `#262632` (hover `#3A3A4A`) | `#17171E` | `opacity: 0.62` (hover `0.85`) | Texto `text-muiMuted` (sem pill) |
| **Selecionado** | `.node-selected` | `#F472B6 !important` | (mantém o do estado) | `0 0 0 2px #F472B6, 0 0 26px rgba(236,72,153,0.28)` | — |
| **Esmaecido (filtro/busca)** | `.node-dimmed` | (mantém) | (mantém) | `opacity: 0.18`, `grayscale(80%)`, `pointer-events: none` | — |

#### Estados da Sincronização na Nuvem (`#btnCloudSync` e `#cloudSyncModal`)

| Estado | Cor principal | Ícone | Classes base |
| :--- | :--- | :--- | :--- |
| `disconnected` | Neutro (`muiMuted`) | `fa-cloud` | `border-muiBorder bg-muiPaper text-muiMuted` |
| `syncing` | Violeta (`muiViolet`) | `fa-arrows-rotate fa-spin` | `border-muiViolet/50 bg-muiViolet/15 text-muiViolet` |
| `pending` | Âmbar (`amber-300`/`400`) | `fa-cloud-arrow-up` | `border-amber-400/50 bg-amber-500/15 text-amber-300` |
| `synced` | Esmeralda (`emerald-400`/`500`) | `fa-cloud` | `border-emerald-500/40 bg-emerald-500/10 text-emerald-400` |
| `error` | Vermelho (`red-400`/`500`) | `fa-cloud-arrow-up` (botão) / `fa-triangle-exclamation` (modal) | `border-red-400/50 bg-red-500/10 text-red-400` |

#### Alertas / Toast / Ações Destrutivas

| Tipo | Classes |
| :--- | :--- |
| **Toast `info`** | `bg-muiPaper border-muiViolet text-muiText` + ícone `fa-circle-info text-muiViolet` |
| **Toast `success`** | `bg-[#241A24] border-muiPink text-muiPink` + ícone `fa-circle-check` |
| **Toast `error`** | `bg-[#2A181C] border-red-400 text-red-200` + ícone `fa-circle-exclamation` |
| **Zona de Perigo (card)** | `bg-[#121216] border-red-500/25` |
| **Botão destrutivo (outline)** | `border-red-500/40 bg-red-500/10 text-red-300 hover:bg-red-500/20 hover:text-red-200` |
| **Botão destrutivo (sólido)** | `bg-red-600 hover:bg-red-500 text-white font-bold` |

---

## 3. Tipografia e Escala de Fonte

- **Família:** `'Roboto', sans-serif` (carregada com pesos `400`, `500`, `600`, `700`).
- **Escala dinâmica (acessibilidade / 4K):**
  - Chave no `localStorage`: `vfx_rpg_skill_tree_settings_v1` (`{ fontScale }`).
  - Intervalo: `85%` a `160%`, passo de `5%`, padrão `100%`.
  - Aplicada via `document.documentElement.style.fontSize = scale + '%'`.
  - Script inline no `<head>` aplica a escala antes do primeiro *paint* para evitar *flash* de tamanho.

### Hierarquia Tipográfica

| Nível | Classe / Tamanho | Peso | Tracking / Caixa | Uso |
| :--- | :--- | :--- | :--- | :--- |
| KPI / Destaque numérico | `text-xl` (`1.25rem`) | `font-bold` | normal | Métricas na view Análises |
| Título de página / view | `text-base` (`1rem`) | `font-bold` | normal | Cabeçalhos de Cursos, Exercícios, Análises e títulos de modais |
| Título da marca (Header) | `text-xs sm:text-base` | `font-bold` | `tracking-wider` | `VFX TRACKER` |
| Título do Drawer | `text-[0.9375rem]` (`15px` @100%) | `font-bold` | `leading-tight` | Habilidade selecionada |
| Título de Modal compacto | `text-sm` (`0.875rem`) | `font-bold` | `leading-tight` | Sobre, Configurações, Nuvem |
| Corpo / Itens de lista | `text-xs` (`0.75rem`) | `font-normal` / `font-medium` | `leading-snug` / `leading-relaxed` | Cards, botões, inputs, descrições |
| UI secundária / Pills | `text-[0.6875rem]` (`11px` @100%) | `font-medium` | normal | Filtros, tabs mobile, resumos, subtítulos de modal |
| Micro-badges / Chips | `text-[0.625rem]` (`10px` @100%) | `font-medium` / `font-semibold` | `uppercase tracking-wider` (quando label de seção) | Chips de status, nível, rótulos de seção |
| Hex Badge | `text-[0.5625rem]` (`9px` @100%) | `font-bold` | `leading-none` | Texto `LVL` / número no rail lateral e badge `Concluído` |

---

## 4. Layout, Grid e Responsividade

### Estrutura Geral (3 colunas)

- **Wrapper principal:** `max-w-[100rem] w-full mx-auto px-3 sm:px-5 py-4 flex flex-col xl:flex-row gap-4`
- **App Bar (`header`):** `sticky top-0 z-30`, altura `h-16` (`64px`), mesma largura máxima `max-w-[100rem]`.
- **Rail esquerdo (Níveis):** `xl:w-52 shrink-0`, card `.mui-paper` com `xl:sticky xl:top-20`.
  - Abaixo de `xl`: lista horizontal com `overflow-x-auto`.
  - Em `xl+`: coluna vertical com linhas conectoras entre hexágonos (`left-[1.5625rem] top-11 w-[2px] h-5 bg-muiBorder`).
- **Área central (`main`):** `flex-1 min-w-0 flex flex-col gap-3`.
  - **Modo Árvore:** container interno `min-w-[47.5rem] md:min-w-0` dentro de `#treeScrollWrapper` com rolagem horizontal em mobile e centralização automática via `centerTreeScroll()`. Ordem visual **bottom-up** (`LVL 100` no topo → `LVL 0` na base), `gap-9 sm:gap-11` entre níveis e `gap-4` entre cards na mesma linha.
  - **Modo Lista:** ordem crescente (`LVL 0` → `LVL 100`), grid `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5`.
- **Drawer direito (Detalhes):** `xl:w-[21.25rem] 2xl:w-[23.125rem] shrink-0`, card `.mui-paper` com `xl:sticky xl:top-20 max-h-[calc(100vh-6rem)] overflow-y-auto`.

### Breakpoints Principais

| Breakpoint | Comportamento |
| :--- | :--- |
| `< sm` | Header compacto, busca oculta, dica de deslize na árvore (`#treeMobileHint`), ícone de editar horas visível (`opacity-70`) |
| `sm` (`640px`) | Busca visível, badge `Árvore de Habilidades` visível, padding `px-5`, ícone de editar horas só no hover/focus do card |
| `md` (`768px`) | Árvore sem `min-w` forçado, dica mobile oculta, grids de 2 colunas em Cursos e 4 em Análises |
| `lg` (`1024px`) | Navegação principal em abas no header visível; barra mobile de abas oculta |
| `xl` (`1280px`) | Layout de 3 colunas ativado (rail + árvore + drawer sticky); pill de progresso global visível |
| `2xl` (`1536px`) | Drawer direito expande de `21.25rem` para `23.125rem` |

### Z-index

| Camada | Classe |
| :--- | :--- |
| SVG de conectores | `z-0` |
| Cards da árvore | `z-10` |
| Header sticky | `z-30` |
| Modais | `z-50` |
| Toast | `z-[60]` |

---

## 5. Catálogo de Componentes e Padrões Reutilizáveis

### 5.1 Superfícies & Cards
- **Superfície primária:** `mui-paper rounded-2xl p-4 sm:p-5` (sombra `0 4px 20px rgba(0, 0, 0, 0.28)`).
- **Sub-painel interno (dentro de modal/view):** `bg-[#121216] border border-muiBorder rounded-xl p-4` (ou `rounded-lg px-3 py-2` para itens compactos).
- **Divisor:** `<hr class="border-muiBorder" />` ou `border-t border-muiBorder`.

### 5.2 Botões
- **CTA Primário (gradiente):** `py-2 rounded-lg mui-gradient-bar text-white text-xs font-bold hover:opacity-95 transition` (ou `font-medium` em botões de fechar).
- **Secundário (outlined):** `py-2 rounded-lg border border-muiBorder text-muiMuted text-xs font-medium hover:text-muiText transition`.
- **Botão de ação com ícone no header:** `w-8 h-8 sm:w-9 sm:h-9 shrink-0 rounded-lg border ... flex items-center justify-center`.
- **Botão de ícone ghost (ex.: fechar modal):** `p-1.5 rounded-lg text-muiMuted hover:text-muiText transition`.
- **Botão `Desfazer`:** desabilitado com `disabled:opacity-35 disabled:cursor-not-allowed`.

### 5.3 Inputs & Formulários
- Todos os campos de texto, `select` e `textarea` usam a classe `.mui-input`:
  - Foco: `outline: none; border-color: #F472B6; box-shadow: 0 0 0 1px rgba(244, 114, 182, 0.35);`
- Estilo base: `px-3 py-2 rounded-lg bg-[#121216] border border-muiBorder text-xs text-muiText placeholder-muiMuted` (em sub-painéis `#121216`, o fundo do input inverte para `bg-muiPaper`).
- Campo de busca no header: formato `rounded-full`.
- Checkboxes e `<input type="range">`: `accent-[#EC4899] cursor-pointer`.

### 5.4 Pills, Chips e Badges
- **Filter Pill ativa:** `bg-muiViolet/20 border-muiViolet text-muiText`
- **Filter Pill inativa:** `bg-[#121216] border-muiBorder text-muiMuted hover:border-muiViolet` (ou `hover:border-muiPink`)
- **Segmented Toggle (Árvore / Lista):** container `rounded-full bg-[#121216] border border-muiBorder p-0.5`; botão ativo Árvore em rosa (`bg-muiPinkStrong/20 text-muiPink border-muiPinkStrong/40`), Lista em violeta (`bg-muiViolet/20 text-muiViolet border-muiViolet/40`).
- **Hex Badge (`.hex-badge`):** `w-9 h-10` com `clip-path: polygon(50% 0%, 95% 25%, 95% 75%, 50% 100%, 5% 75%, 5% 25%)`.

### 5.5 Cards de Habilidade (`.skill-card`)
- Estrutura: `rounded-xl border px-3 py-2.5 flex items-center gap-2.5` (`max-w-[14.0625rem]` no Modo Árvore).
- Container de ícone: `w-9 h-9 rounded-lg border flex items-center justify-center text-sm shrink-0`.
- Botão rápido de editar horas: `absolute top-1.5 right-1.5` (aparece com `sm:opacity-0 sm:group-hover:opacity-100 focus:opacity-100`).
- Conectores SVG entre cards: curva Bézier cúbica `M x1 y1 C x1 midY, x2 midY, x2 y2`:
  - Origem concluída + destino concluído/em progresso: `stroke="url(#gradActiveLink)"`, `stroke-width="2.4"`.
  - Só origem concluída: `stroke="rgba(157, 107, 255, 0.45)"`, `stroke-width="1.5"`.
  - Caso contrário: `stroke="rgba(62, 62, 82, 0.6)"`, `stroke-width="1.5"`.

### 5.6 Modais
- Overlay: `hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm`.
- Container: `mui-paper rounded-2xl max-w-md` (ou `max-w-sm`) `w-full p-5 animate-modal`.
- Header padrão: ícone em `w-10 h-10 rounded-xl` com gradiente violeta/rosa + título + badge/subtítulo + botão `fa-xmark` à direita.
- Fechamento: clique no overlay (nos modais que implementam) e tecla `Escape`.

---

## 6. Iconografia (Font Awesome 6.5.1)

- **Marca / Escudo:** `fa-solid fa-shield-halved` (replicado geometricamente em [`favicon.svg`](favicon.svg) com faísca de 4 pontas `#F3F4F6` e nós decorativos `#9D6BFF`/`#F472B6`).
- **Navegação:** `fa-diagram-project` (Árvore), `fa-graduation-cap` (Cursos), `fa-dumbbell` (Exercícios), `fa-chart-column` (Análises).
- **Ações globais:** `fa-magnifying-glass`, `fa-plus`, `fa-cloud`, `fa-gear`, `fa-circle-info`, `fa-rotate-left` (Desfazer), `fa-pen` (Editar), `fa-trash-can` (Excluir), `fa-xmark` (Fechar).
- **Modais / Configurações:** `fa-text-height`, `fa-database`, `fa-download`, `fa-upload`, `fa-triangle-exclamation`, `fa-clock`, `fa-hard-drive`, `fa-brands fa-google`, `fa-arrows-rotate`.
- **Habilidades padrão:** `fa-palette`, `fa-shapes`, `fa-person-running`, `fa-braille`, `fa-film`, `fa-cube`, `fa-bahai`, `fa-gem`, `fa-fire-flame-curved`, `fa-video`, `fa-tornado`, `fa-gauge-high`, `fa-crown` (personalizadas: `fa-star`).

---

## 7. Animações, Transições e Scrollbar

- **Modal (`.animate-modal`):** `fadeInScale 0.18s cubic-bezier(0.16, 1, 0.3, 1)` (`scale(0.96) → scale(1)`, `opacity: 0 → 1`).
- **Toast (`.animate-toast`):** `toastUp 0.22s ease-out` (`translate(-50%, 16px) → translate(-50%, 0)`, `opacity: 0 → 1`). Duração de exibição: `2600ms`.
- **Progress bars:** `transition-all duration-300`.
- **Cards de habilidade:** `transition-all duration-150`.
- **Sync ativo:** `fa-spin` no ícone `fa-arrows-rotate`.
- **Scrollbar customizado (`::-webkit-scrollbar`):** `7px`, track `#121216`, thumb `#2E2E3A` (`border-radius: 4px`), hover `#9D6BFF`.

---

## 8. Acessibilidade e Atalhos

- **Semântica ARIA:** `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, `aria-label`, `aria-live="polite"` (escala de fonte), `role="button"` + `tabindex="0"` nos `.skill-card`.
- **Teclado:**
  - `Enter` / `Space` em um `.skill-card`: seleciona a habilidade.
  - `Ctrl+Z` / `Cmd+Z` (fora de `INPUT`/`TEXTAREA`): desfaz a última ação (histórico de até 30 snapshots).
  - `Escape`: fecha qualquer modal aberto.

---

## 9. Histórico de Padronização (Pontos Corrigidos)

Inconsistências identificadas na análise inicial e corrigidas em `index.html`:

1. **Tamanhos em `px` fixo → `rem`:** `#cloudSyncModal` e `#btnUndoModal` migrados de `text-[10px]` / `text-[11px]` para `text-[0.625rem]` / `text-[0.6875rem]` (escala 4K consistente).
2. **`backdrop-blur-xs` → `backdrop-blur-sm`:** todos os modais atualizados para utilitário compatível com Tailwind v3 Play CDN.
3. **Peso `600` (`font-semibold`) carregado:** link do Google Fonts atualizado para `Roboto:wght@400;500;600;700`.
4. **Comentário no `<head>`:** atualizado de `Roboto & Inter` para `Roboto`.
5. **`.hex-badge` (`allDone`):** removida a classe `border-muiPink` sem efeito sob `clip-path`.
6. **Largura máxima:** mantida padronizada em `max-w-[100rem]` com `px-3 sm:px-5`.

---

## 10. Checklist Rápido para Novas Features / UI

- [ ] Usar tokens `mui*` (`muiBg`, `muiPaper`, `muiPaperAlt`, `muiBorder`, `muiViolet`, `muiPink`, `muiPinkStrong`, `muiText`, `muiMuted`).
- [ ] Usar **`rem`** para fontes e dimensões estruturais (respeitar escala `85%`–`160%`).
- [ ] Containers principais com `mui-paper rounded-2xl`; sub-blocos internos com `bg-[#121216] border border-muiBorder rounded-xl`.
- [ ] Inputs/selects/textareas com `.mui-input`.
- [ ] CTAs primários com `.mui-gradient-bar text-white`; ações secundárias outlined em `border-muiBorder`.
- [ ] Modais com `.animate-modal`, `role="dialog"`, `aria-modal="true"`, suporte a `Escape` e foco visual claro.
- [ ] Ícones Font Awesome 6.5.1 consistentes com o catálogo da Seção 6.
- [ ] Testar responsividade em mobile (`< sm`), tablet (`md`/`lg`) e desktop largo (`xl`/`2xl`).
