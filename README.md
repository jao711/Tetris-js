# 🟦 TETRIS JS

> Um Tetris clássico construído do zero com **JavaScript **


```
████████╗███████╗████████╗██████╗ ██╗███████╗
╚══██╔══╝██╔════╝╚══██╔══╝██╔══██╗██║██╔════╝
   ██║   █████╗     ██║   ██████╔╝██║███████╗
   ██║   ██╔══╝     ██║   ██╔══██╗██║╚════██║
   ██║   ███████╗   ██║   ██║  ██║██║███████║
   ╚═╝   ╚══════╝   ╚═╝   ╚═╝  ╚═╝╚═╝╚══════╝
```


## ✨ Features

- 🎮 **5 tetraminos** — L, Z, T, O e I com rotação em 4 direções
- 🎨 **5 cores aleatórias** por peça — cada descida é diferente
- 👁️ **Preview da próxima peça** em tempo real
- 🔊 **Efeitos sonoros** — freeze, linha completa e game over
- ⚡ **Velocidade progressiva** — o jogo acelera conforme o score sobe (7 níveis)
- 📱 **Responsivo** — suporte a botões mobile para telas pequenas
- ⌨️ **Controles por teclado** — ↑ ↓ ← →



## 🧠 Como foi feito

Nenhuma biblioteca de jogo. Nenhum canvas. Só **HTML + CSS + JS**.

O grid é construído com `div`s. As peças são arrays de índices relativos à posição atual no grid. A detecção de colisão verifica a classe `filled` em cada célula vizinha. A remoção de linhas reorganiza o array de `$gridSquares` em tempo real.

```js
// Exemplo: como uma peça é definida
const lShape = [
  [1, 2, gridWidth + 1, gridWidth*2 + 1],   // rotação 0
  [gridWidth, gridWidth+1, gridWidth+2, gridWidth*2+2], // rotação 1
  ...
]
```


## 📁 Estrutura

```
tetris-js/
├── index.html
├── style.css
├── script.js
└── audios/
    ├── audios_tetraminoFreeze.wav
    ├── audios_completedLine.wav
    └── audios_gameOver.wav
```

## 💡 O que aprendi

- Manipulação do DOM sem frameworks
- Gerenciamento de estado com variáveis simples
- Lógica de colisão baseada em índices de array
- Sistema de loop de jogo com `setInterval` dinâmico
- Responsividade adaptada para mobile via `matchMedia`


---

Feito com ☕ e muita vontade de entender o que está acontecendo por baixo dos frameworks.
