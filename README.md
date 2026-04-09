# 🐍 Snake Game

Jogo Snake clássico desenvolvido com **HTML5 puro**, **CSS3** e **JavaScript Vanilla** — sem frameworks, sem dependências externas. Totalmente responsivo, funciona no desktop (teclado) e no celular (D-pad + swipe).

**Dev:** Valdeney Sousa  
**Repositório:** https://github.com/grimoverlord2809/snake

---

## 📋 Índice

- [Como jogar](#-como-jogar)
- [Funcionalidades](#-funcionalidades)
- [Estrutura do arquivo](#-estrutura-do-arquivo)
- [HTML — Telas e componentes](#-html--telas-e-componentes)
- [CSS — Estilos e animações](#-css--estilos-e-animações)
- [JavaScript — Variáveis globais](#-javascript--variáveis-globais)
- [JavaScript — Funções](#-javascript--funções)
- [Configurações disponíveis](#-configurações-disponíveis)
- [Sistema de pontuação e níveis](#-sistema-de-pontuação-e-níveis)
- [Controles](#-controles)

---

## 🎮 Como jogar

1. Abra o arquivo `index.html` em qualquer navegador moderno.
2. Aguarde a tela de loading terminar (~4 segundos).
3. Escolha a **velocidade** e a quantidade de **obstáculos** no painel de configurações.
4. Clique em **▶ Iniciar**.
5. Direcione a cobra para comer as maçãs vermelhas.
6. Evite bater nas paredes, no próprio corpo e nos obstáculos.
7. A cada 5 maçãs consumidas, o nível sobe e a cobra fica levemente mais rápida.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Loading animado | Logo SVG + barra de progresso com fade-in sequencial |
| Configuração de velocidade | 4 opções: Lenta, Normal, Rápida, Turbo |
| Configuração de obstáculos | Nenhum, Poucos (5), Muitos (10) segmentos de parede |
| Sistema de níveis | Sobe de nível a cada 5 comidas, acelerando progressivamente |
| Multiplicador de pontos | Pontuação maior em velocidades mais altas |
| Pausa | Botão ⏸ ou tecla Espaço durante o jogo |
| Recorde salvo | Highscore persistido via `localStorage` |
| Cobra com gradiente e olhos | Visual aprimorado com direção dos olhos dinâmica |
| Obstáculos tipo tijolo | Paredes geradas aleatoriamente com textura visual |
| Game over com modal | Modal com pontuação, recorde e badge "Novo Recorde!" |
| Canvas responsivo | Tamanho ajustado automaticamente para a tela do dispositivo |
| Controle mobile (D-pad) | Botões direcionais visíveis em telas ≤ 520px |
| Controle por swipe | Deslizar o dedo no canvas para mudar direção |
| Animação de shake | Canvas treme ao colidir |
| Animação de flash | Pontuação pulsa ao comer |
| Animação de level up | Número do nível aumenta em dourado ao subir |

---

## 📁 Estrutura do arquivo

O projeto é um único arquivo `index.html` autocontido, dividido em três seções:

```
index.html
├── <head>          → meta tags, título, todo o CSS inline
├── <body>
│   ├── #loading    → tela de loading (SVG logo + barra)
│   ├── #modal      → modal de game over
│   └── #panel      → painel do jogo (scores, config, canvas, d-pad)
└── <script>        → toda a lógica do jogo em JavaScript
```

---

## 🏗 HTML — Telas e componentes

### `#loading` — Tela de carregamento
```html
<div id="loading"> ... </div>
```
Exibida enquanto o jogo carrega. Contém:
- **`.logo-wrap`** — SVG inline da cobra (110×110px) desenhado com `<rect>`, `<circle>` e `<line>`.
- **`<h1>`** — Título do jogo com efeito `text-shadow` verde neon.
- **`.dev`** — Nome do desenvolvedor em cinza.
- **`.loading-bar-wrap` / `.loading-bar`** — Barra de progresso animada via `@keyframes loadProgress`.

Após ~4,4 segundos, o CSS faz `fadeOut` e o JavaScript exibe o `#panel`.

---

### `#modal` — Modal de Game Over
```html
<div id="modal"> ... </div>
```
Fica oculto (`display:none`). Quando o jogo termina, recebe a classe `.show` e passa a `display:flex`.

Contém:
- **`#badge-record`** — Badge laranja "🏆 Novo Recorde!", exibido apenas quando o jogador bate o recorde.
- **`#modal-score`** / **`#modal-highscore`** — Pontuação da partida e recorde histórico.
- **`#modal-meta`** — Mostra a velocidade e modo de obstáculos usados na partida.
- **`.btn-play`** — Chama `closeModal()` → reinicia o jogo imediatamente.
- **`.btn-menu`** — Chama `backToMenu()` → volta ao painel de configurações.

---

### `#panel` — Painel principal do jogo
```html
<div id="panel"> ... </div>
```
Inicialmente oculto. Exibido após o loading via `setTimeout`.

#### `.top-row` — Título + botão de pausa
- **`<h1>`** — Título "🐍 Snake Game".
- **`#btn-pause`** — Botão ⏸/▶ para pausar/retomar. Oculto antes do jogo iniciar.

#### `.scores` — Placar
Três cards lado a lado:
- **`#score`** — Pontuação atual da partida.
- **`#highscore`** — Maior pontuação já alcançada (salva no `localStorage`).
- **`#level`** — Nível atual do jogador.

#### `#settings-card` — Configurações
Visível antes de iniciar. Recebe a classe `.locked` durante o jogo, ficando semitransparente e não clicável.

- **`.speed-pills`** — 4 botões pill para escolher a velocidade.
  - `data-speed="slow"` → 🐢 Lenta
  - `data-speed="normal"` → ▶ Normal *(padrão)*
  - `data-speed="fast"` → ⚡ Rápida
  - `data-speed="turbo"` → 🔥 Turbo

- **`.obs-pills`** — 3 botões pill para escolher obstáculos.
  - `data-obs="0"` → 🚫 Nenhum *(padrão)*
  - `data-obs="5"` → 🧱 Poucos
  - `data-obs="10"` → 🧱🧱 Muitos

#### `#btn-start` — Botão Iniciar
Chama `startGame()` ao ser clicado.

#### `<canvas id="game">` — Área de jogo
Todo o jogo é renderizado aqui via Canvas 2D API. Tamanho definido dinamicamente por `resizeCanvas()`.

#### `#dpad` — Controles mobile
Grade 3×3 com 4 botões direcionais (▲ ▼ ◀ ▶) e 5 espaços invisíveis. Visível apenas em telas ≤ 520px via `@media`.

---

## 🎨 CSS — Estilos e animações

### Reset global
```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
```
Garante que padding e border sejam incluídos no tamanho dos elementos, sem margens indesejadas.

---

### Animações (`@keyframes`)

| Nome | Efeito | Usado em |
|---|---|---|
| `fadeInUp` | Opacidade 0→1 + sobe 14px | Elementos do loading |
| `fadeOut` | Opacidade 1→0 + `visibility:hidden` | Tela de loading |
| `loadProgress` | Largura 0→100% | Barra de progresso |
| `flashScore` | Escala 1→1.5 + cor verde clara | Pontuação ao comer |
| `levelUp` | Escala 1→1.6 + cor dourada→verde | Número do nível ao subir |
| `shake` | Translação horizontal ±7px | Canvas ao colidir |

---

### `.speed-pill.active` / `.obs-pill.active`
Os pills selecionados recebem a classe `.active`:
- Speed pills ativos ficam com fundo **verde** (`#22c55e`).
- Obs pills ativos ficam com fundo **âmbar** (`#f59e0b`).

---

### `#settings-card.locked`
```css
#settings-card.locked { opacity: .35; pointer-events: none; }
```
Durante o jogo, as configurações ficam visuais mas não clicáveis.

---

### `canvas.shake`
```css
canvas.shake { animation: shake .4s ease; }
```
Aplicada e removida programaticamente via `classList` ao ocorrer Game Over.

---

### `@media (max-width: 520px)`
```css
@media (max-width: 520px) { #dpad { display: grid; } }
```
Exibe o D-pad somente em dispositivos móveis (telas menores que 520px).

---

## 📦 JavaScript — Variáveis globais

```js
const canvas = document.getElementById("game");
const ctx    = canvas.getContext("2d");  // contexto 2D para desenho
const GRID   = 20;                       // número de células em cada eixo (20×20)
let BOX, COLS, ROWS;                     // tamanho de cada célula em px; colunas; linhas
```

### Tabelas de configuração
```js
const SPEEDS    = { slow:280, normal:180, fast:100, turbo:58 };
// Intervalo em milissegundos entre cada passo da cobra.
// Quanto menor o valor, mais rápida a cobra.

const SCORE_MUL = { slow:1, normal:2, fast:3, turbo:5 };
// Multiplicador de pontos por comida consumida, de acordo com a velocidade.

const SPEED_LBL = { slow:"🐢 Lenta", normal:"▶ Normal", fast:"⚡ Rápida", turbo:"🔥 Turbo" };
// Rótulo legível para exibir no modal de Game Over.
```

### Estado do jogo
```js
let speedKey  = "normal";  // velocidade selecionada pelo usuário
let obsCount  = 0;         // qtd de segmentos de obstáculos selecionada

let snake     = [];        // array de objetos {x, y} — índice 0 é a cabeça
let dir       = "RIGHT";   // direção atual da cobra (executada no próximo step)
let nextDir   = "RIGHT";   // próxima direção (buffer p/ evitar reversão imediata)
let food      = {};        // posição da comida {x, y}
let ticker    = null;      // referência do setInterval do loop do jogo
let walls     = [];        // array de objetos {x, y} representando os obstáculos

let score     = 0;         // pontuação atual
let foodEaten = 0;         // contador de comidas consumidas (base para level up)
let level     = 1;         // nível atual
let scoreMul  = 2;         // multiplicador ativo na partida
let baseSpeed = 180;       // velocidade base da partida (ms) — decresce com level up

let running   = false;     // true enquanto o jogo está rodando
let paused    = false;     // true enquanto o jogo está pausado

let highscore = parseInt(localStorage.getItem("snake_hs") || "0");
// Recorde carregado do localStorage ao abrir a página.
```

---

## 🔧 JavaScript — Funções

### `resizeCanvas()`
```js
function resizeCanvas() { ... }
```
**O que faz:** Calcula o maior tamanho quadrado possível para o canvas respeitando a tela do dispositivo.

**Lógica:**
1. Pega a largura disponível (`window.innerWidth - 20`).
2. Pega a altura disponível, descontando o espaço da UI (~280px) e do D-pad (~185px em mobile).
3. Pega o menor entre largura, altura e 420px.
4. Arredonda para múltiplo de 20 (GRID) para que as células se encaixem perfeitamente.
5. Define `canvas.width`, `canvas.height`, `BOX` (px por célula), `COLS` e `ROWS`.

Chamada na inicialização, no `resize` da janela e no `startGame()`.

---

### `startGame()`
```js
function startGame() { ... }
```
**O que faz:** Reinicia todos os estados e começa o loop do jogo.

**Passo a passo:**
1. Chama `resizeCanvas()` para adaptar ao tamanho atual da tela.
2. Chama `generateWalls()` para criar novos obstáculos.
3. Cria a cobra com 1 segmento no centro do grid.
4. Reseta `score`, `foodEaten`, `level`, `paused`, `running`.
5. Carrega `scoreMul` e `baseSpeed` da tabela de configuração conforme `speedKey`.
6. Atualiza o DOM (score, level, exibe btn-pause, trava settings-card).
7. Gera a primeira comida com `randomFood()`.
8. Cancela qualquer `setInterval` anterior e cria um novo com `setInterval(step, baseSpeed)`.

---

### `randomFood()`
```js
function randomFood() { ... }
```
**O que faz:** Gera uma posição aleatória para a comida, garantindo que não caia sobre a cobra nem sobre um obstáculo.

Usa um loop `do...while` que sorteia `{x, y}` e verifica:
- `snake.some(...)` → não coincide com nenhum segmento da cobra.
- `isWall(p.x, p.y)` → não coincide com nenhum tijolo.

---

### `generateWalls()`
```js
function generateWalls() { ... }
```
**O que faz:** Gera os obstáculos de forma aleatória no grid.

**Lógica:**
1. Se `obsCount === 0`, retorna sem fazer nada.
2. Cria um `Set` de posições proibidas cobrindo uma área 7×7 ao redor do centro (onde a cobra começa), para garantir que o jogador nunca nasça bloqueado.
3. Para cada `obsCount` obstáculos:
   - Sorteia uma posição inicial aleatória (tenta até 80 vezes para evitar a área proibida).
   - Define um comprimento aleatório entre 2 e 4 células.
   - Define orientação aleatória (horizontal ou vertical).
   - Preenche as células do segmento em `walls[]`, adicionando cada posição ao `Set` de proibidas para evitar sobreposição.

---

### `isWall(x, y)`
```js
function isWall(x, y) { return walls.some(w => w.x === x && w.y === y); }
```
**O que faz:** Retorna `true` se a posição `(x, y)` é um obstáculo. Usado na detecção de colisão e na geração de comida.

---

### `step()` — Loop principal do jogo
```js
function step() { ... }
```
Executada a cada intervalo pelo `setInterval`. Contém toda a lógica de jogo e renderização em sequência:

#### 1. Renderização do fundo
```js
ctx.fillStyle = "#050e05";
ctx.fillRect(0, 0, canvas.width, canvas.height);
```
Pinta o fundo escuro a cada frame (apaga o frame anterior).

#### 2. Grade visual sutil
Desenha linhas finas com `ctx.strokeStyle = "rgba(255,255,255,.035)"` para criar a grelha de fundo decorativa.

#### 3. Obstáculos (tijolos)
Para cada posição em `walls[]`:
- Desenha um retângulo marrom arredondado com `roundRect()`.
- Desenha duas linhas internas simulando a textura de tijolos.

#### 4. Cobra com gradiente
```js
snake.forEach((p, i) => {
  const t = Math.min(i / Math.max(snake.length - 1, 1), 1);
  const g = Math.round(197 - t * 65);
  ctx.fillStyle = `rgb(34,${g},94)`;
  roundRect(...);
});
```
- Índice `0` (cabeça): cor fixa `#4ade80` (verde claro).
- Demais segmentos: gradiente progressivo do verde claro ao verde escuro, calculado pelo índice relativo `t` (0 = cabeça, 1 = cauda).

#### 5. Olhos da cabeça
Dois círculos brancos (esclerótica) com dois círculos pretos (pupila) posicionados de acordo com a direção atual (`dir`):
- `RIGHT`/`LEFT` → olhos na borda esquerda ou direita, alinhados verticalmente.
- `UP`/`DOWN` → olhos na borda superior ou inferior, alinhados horizontalmente.

#### 6. Comida (maçã)
- Círculo vermelho (`#ef4444`) centralizado na célula.
- Pequeno círculo semitransparente no canto superior esquerdo simulando reflexo de luz.
- Linha verde no topo simulando o cabinho.

#### 7. Cálculo da próxima posição da cabeça
```js
const nh = { ...snake[0] };
if (dir === "UP")    nh.y -= 1;
// ...etc
```
A posição é representada em células do grid (não em pixels), por isso incrementa/decrementa em 1.

#### 8. Verificação de colisão
```js
if (nh.x < 0 || nh.y < 0 || nh.x >= COLS || nh.y >= ROWS ||
    bodyCheck.some(p => p.x === nh.x && p.y === nh.y) ||
    isWall(nh.x, nh.y)) {
  gameOver(); return;
}
```
- **Parede do grid:** cabeça saiu dos limites.
- **Corpo:** `bodyCheck` é o array da cobra sem o último segmento (pois ele vai sair no mesmo frame) — exceto se a cobra for comer (neste caso o corpo cresce, então o último segmento permanece).
- **Obstáculo:** `isWall()` verifica colisão com tijolos.

#### 9. Comer comida / mover
- **Comeu:** incrementa `score` (pelo `scoreMul`), `foodEaten`, atualiza DOM, verifica level up, gera nova comida. O corpo **não** é removido (`snake.pop()` não é chamado → cobra cresce).
- **Não comeu:** remove o último segmento (`snake.pop()`), mantendo o tamanho atual.
- Em ambos os casos: insere a nova cabeça no início (`snake.unshift(nh)`).

#### 10. Level up
```js
const newLevel = Math.floor(foodEaten / 5) + 1;
if (newLevel !== level) {
  const newInterval = Math.max(baseSpeed - (level - 1) * 5, Math.round(baseSpeed * 0.5));
  clearInterval(ticker);
  ticker = setInterval(step, newInterval);
}
```
A cada 5 comidas, o nível sobe. O novo intervalo reduz 5ms por nível, mas nunca abaixo de 50% da velocidade base.

---

### `setDir(d)`
```js
function setDir(d) {
  if (!running) return;
  const opp = { UP:"DOWN", DOWN:"UP", LEFT:"RIGHT", RIGHT:"LEFT" };
  if (dir !== opp[d]) nextDir = d;
}
```
**O que faz:** Atualiza a próxima direção (`nextDir`) com proteção contra reversão imediata (a cobra não pode ir diretamente para o sentido oposto ao atual).

Usado por: teclado, swipe e D-pad.

---

### `onDpad(e, d)`
```js
function onDpad(e, d) { e.preventDefault(); setDir(d); }
```
Handler dos botões do D-pad. Chama `e.preventDefault()` para evitar comportamento padrão do touch (scroll da página) antes de chamar `setDir()`.

---

### `togglePause()`
```js
function togglePause() { ... }
```
**O que faz:** Alterna entre pausado e rodando.

- Se `paused = true`: o `step()` retorna imediatamente no início sem atualizar nada.
- Quando pausado, desenha sobre o canvas uma sobreposição escura com o texto "⏸ Pausado".
- Atualiza o ícone do `#btn-pause` entre ⏸ e ▶.

---

### `roundRect(c, x, y, w, h, r)`
```js
function roundRect(c, x, y, w, h, r) { ... }
```
**O que faz:** Desenha um retângulo com cantos arredondados no canvas usando `arcTo()`.

**Parâmetros:**
- `c` — contexto 2D do canvas
- `x`, `y` — posição do canto superior esquerdo (em pixels)
- `w`, `h` — largura e altura (em pixels)
- `r` — raio dos cantos

Usado para desenhar cada segmento da cobra e os tijolos dos obstáculos.

---

### `drawIdle()`
```js
function drawIdle() { ... }
```
**O que faz:** Renderiza o canvas no estado de espera (antes de iniciar ou após voltar ao menu). Desenha fundo escuro, grade sutil e o texto "Pressione ▶ Iniciar" centralizado.

---

### `gameOver()`
```js
function gameOver() { ... }
```
**O que faz:** Encerra a partida atual.

**Passo a passo:**
1. Cancela o `setInterval` (`clearInterval(ticker)`).
2. Define `running = false`, `paused = false`.
3. Adiciona a classe `.shake` ao canvas para o efeito de tremida.
4. Verifica se o `score` atual supera o `highscore`:
   - Se sim, atualiza `highscore`, salva no `localStorage` e atualiza o DOM.
5. Preenche o modal com os dados da partida (`score`, `highscore`, meta-info de velocidade/obstáculos).
6. Exibe o badge "🏆 Novo Recorde!" se aplicável.
7. Esconde o `#btn-pause`.
8. Adiciona a classe `.show` ao modal.

---

### `closeModal()`
```js
function closeModal() {
  document.getElementById("modal").classList.remove("show");
  startGame();
}
```
**O que faz:** Fecha o modal de Game Over e inicia uma nova partida com as mesmas configurações.

---

### `backToMenu()`
```js
function backToMenu() {
  document.getElementById("modal").classList.remove("show");
  document.getElementById("settings-card").classList.remove("locked");
  document.getElementById("btn-pause").style.display = "none";
  drawIdle();
}
```
**O que faz:** Fecha o modal e volta para o estado de menu (configurações desbloqueadas, canvas idle).

---

## ⚙ Configurações disponíveis

### Velocidade

| Opção | Intervalo base | Multiplicador de pontos |
|---|---|---|
| 🐢 Lenta | 280ms | ×1 |
| ▶ Normal | 180ms | ×2 |
| ⚡ Rápida | 100ms | ×3 |
| 🔥 Turbo | 58ms | ×5 |

> O intervalo representa o tempo entre cada passo da cobra. Quanto menor, mais rápida.

### Obstáculos

| Opção | `data-obs` | Segmentos gerados |
|---|---|---|
| 🚫 Nenhum | 0 | 0 |
| 🧱 Poucos | 5 | 5 grupos de 2–4 células |
| 🧱🧱 Muitos | 10 | 10 grupos de 2–4 células |

> Os obstáculos são gerados aleatoriamente a cada nova partida. A área central (7×7) é sempre protegida para o jogador não nascer bloqueado.

---

## 📈 Sistema de pontuação e níveis

```
Pontos por comida = scoreMul (definido pela velocidade escolhida)

Nível = floor(foodEaten / 5) + 1
→ Sobe de nível a cada 5 comidas consumidas

Novo intervalo ao subir de nível:
  novoIntervalo = max(baseSpeed - (level - 1) × 5ms, baseSpeed × 50%)
→ A cobra acelera suavemente, mas nunca mais que o dobro da velocidade base escolhida
```

**Exemplo com Normal (180ms, ×2):**
| Nível | Comidas | Intervalo | Pontos acumulados |
|---|---|---|---|
| 1 | 0–4 | 180ms | 0–8 |
| 2 | 5–9 | 175ms | 10–18 |
| 3 | 10–14 | 170ms | 20–28 |
| 10 | 45–49 | 135ms | 90–98 |
| máx | 36+ | 90ms (50%) | — |

---

## 🕹 Controles

| Plataforma | Ação | Controle |
|---|---|---|
| Desktop | Mover | `↑` `↓` `←` `→` (setas do teclado) |
| Desktop | Pausar | `Espaço` |
| Mobile | Mover | D-pad na tela (aparece automaticamente) |
| Mobile | Mover | Swipe (deslizar o dedo no canvas) |
| Desktop / Mobile | Pausar | Botão ⏸ na tela |

---

## 🛠 Tecnologias

- **HTML5** — estrutura e Canvas 2D API para renderização
- **CSS3** — animações (`@keyframes`), `clamp()`, `min()`, CSS Grid, Flexbox, `@media` query
- **JavaScript ES6+** — `const`/`let`, arrow functions, spread operator, template literals, `Set`, `localStorage`

---

## 📄 Licença

Projeto livre para uso educacional.
