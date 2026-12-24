# Mortal-Kode — TADS Edition | IFPI









Jogo de luta arcade 2D inspirado nos clássicos dos anos 90 com temática de **Análise e Desenvolvimento de Sistemas (TADS)** — desenvolvido em **HTML5, CSS3, Vanilla JavaScript e Canvas API**, sem frameworks externos, com suporte a **PC, celular (touch)** e **multiplayer online 1v1 via WebSocket**.

> _"Do código ao combate. Que comece a batalha!"_

**[Jogar agora no navegador (GitHub Pages)](https://www.google.com/search?q=https%3A%2F%2Fvictor-sarris.github.io%2Fmortal-kombate-tads%2F)**

---

## Funcionalidades

- **Estética Pixel-Art 16-bit unificada:** tela inicial, seleção de personagens, logos em pixel-art, cronômetro de 99 segundos, menu de pausa e efeitos visuais de impacto/combo com fonte `'Press Start 2P'`.
- **Três modos de jogo:**
  - **2P Local** no mesmo teclado (`WASD` vs. `Setas`).
  - **1P vs. CPU** com três níveis de dificuldade (`Fácil`, `Médio` e `Difícil` em `js/ai.js`).
  - **Multiplayer Online 1v1** via WebSocket com salas privadas por código de 4 caracteres (`js/network.js`, `server/`).
- **7 lutadores jogáveis** em grade arcade de 12 slots (5 slots reservados para expansão), cada um com retrato, prévia, cor temática, golpe especial e 11 conjuntos de animação.
- **Seletor de arenas** diretamente na tela de seleção, com 4 cenários inspirados no cotidiano universitário + opção **Aleatório**.
- **Combate 2D em Canvas API:** física de pulo e agachamento, ataques aéreos, defesa em pé/agachada, *hitstop*, barra de especial dividida em 3 segmentos, cronômetro de 99s por round (melhor de 3) e efeitos sonoros sintetizados (`js/audio.js`).
- **Controles Touch para celular:** D-Pad direcional à esquerda, botões circulares em formato de cruz à direita (`ESP`, `SOCO`, `CHUTE`, `DEF`), botões de ação rápida (`PAUSA`, `OK`, `TELA`) e suporte a multi-toque (`js/touchControls.js`).
- **Modo Tela Cheia (PC e Celular):** ativável por `Alt + Enter` ou pelos botões **TELA CHEIA** / **TELA**, com ajuste de área segura (`viewport-fit=cover`, `100dvh`) e fallback automático no iOS Safari (`js/fullscreen.js`).

---

## Personagens e Cenários

### Lutadores disponíveis (7 de 12 slots)

| Código | Personagem | Pasta | Golpe Especial | Velocidade / Pulo | Animações |
| :---: | :--- | :--- | :--- | :---: | :--- |
| `01` | **Sarrís** | `assets/personagens/sarris/` | Golpe Sarrís | `230` / `520` | `idle` (5), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (5), `hurt` (5), `defeat` (5), `victory` (5) |
| `02` | **Sabrina** | `assets/personagens/sabrina/` | Golpe Sombrio | `240` / `530` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |
| `03` | **Isac** | `assets/personagens/isac/` | Golpe da Raposa | `240` / `530` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |
| `04` | **Jamily** | `assets/personagens/jamily/` | Rajada Verde | `240` / `530` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |
| `05` | **Izaque** | `assets/personagens/izaque/` | Loop Nerd | `230` / `520` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |
| `06` | **Yasmim** | `assets/personagens/yasmim/` | Rajada Rubra | `235` / `525` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |
| `07` | **Pedro Lucas** | `assets/personagens/pedro_lucas/` | Macaxera | `235` / `525` | `idle` (4), `walk` (6), `jump` (5), `crouch` (5), `block` (4), `punch` (6), `kick` (5), `special` (4), `hurt` (5), `defeat` (5), `victory` (5) |

Cada pasta de lutador inclui ainda `portrait.png`, `preview.png`, `README.txt` e sprites de projétil em `projectile/` (prontos para futura integração de ataques à distância).

### Cenários (`assets/cenarios/`)

- **Estacionamento** — `estacionamento.png`
- **Estacionamento 02** — `estacionamento02.png`
- **Biblioteca** — `biblioteca.png`
- **Igreja** — `igreja.png`
- **Aleatório** — sorteia automaticamente uma das 4 arenas ao iniciar a partida.

---

## Controles

### Menus e Sistema

| Tela / Ação | Entrada (PC) | Entrada (Celular) |
| :--- | :--- | :--- |
| **Iniciar (`PRESS START`)** | Clique, `Enter` ou `Espaço` | Toque na tela |
| **Selecionar lutador (P1 / P2)** | `WASD` (P1) · `Setas` (P2) | Toque direto no card |
| **Confirmar seleção / Iniciar luta** | `Enter` ou botão **LUTAR** | Botão **LUTAR** |
| **Alternar modo (2P / CPU) e arena** | Botões na tela / `C` / `Tab` | Toque nos seletores |
| **Pausar / Voltar** | `Esc` | Botão `PAUSA` |
| **Reiniciar após fim da partida** | `Enter` | Botão `OK` |
| **Alternar Tela Cheia** | `Alt + Enter` ou botão **TELA CHEIA** | Botão **TELA CHEIA** / `TELA` |

### Combate

| Ação | Jogador 1 (PC) | Jogador 2 (PC) | Celular (Touch) |
| :--- | :---: | :---: | :---: |
| **Mover / Pular / Agachar** | `W` `A` `S` `D` | `↑` `←` `↓` `→` | D-Pad (esquerda) |
| **Soco** | `F` | `J` ou `Numpad 1` | Botão `SOCO` |
| **Chute** | `G` | `K` ou `Numpad 2` | Botão `CHUTE` |
| **Defesa** | `H` | `L` ou `Numpad 3` | Botão `DEF` |
| **Golpe Especial** _(consome 1/3 da barra)_ | `F + G` | `J + K` ou `Numpad 1 + 2` | Botão `ESP` |

> O mapeamento físico completo das teclas está definido em [js/gameManager.js](https://www.google.com/search?q=js%2FgameManager.js) (`INPUT_MAP`) e processado por [js/input.js](https://www.google.com/search?q=js%2Finput.js).

---

## Como Executar Localmente

Por utilizar carregamento dinâmico de imagens via navegador, execute o projeto com um servidor HTTP local (evita restrições de CORS em `file://`).

### 1. Clone o repositório

```bash
git clone https://github.com/Victor-Sarris/mortal-kombate-tads.git
cd mortal-kombate-tads
```

### 2. Suba o servidor HTTP do jogo

- **VS Code (recomendado):** abra a pasta no editor, instale a extensão **Live Server** e clique em _Go Live_ no arquivo `index.html`.
- **Python 3:**
  ```bash
  python -m http.server 5500
  ```
  Acesse `http://localhost:5500` no navegador.
- **Node.js (`npx`):**
  ```bash
  npx serve .
  ```

### 3. Modo Multiplayer Online (opcional)

Para jogar em rede (duas abas, LAN ou internet), inicie o servidor WebSocket incluído em `server/`:

```bash
cd server
npm install
npm start
```

Na tela de seleção de personagens, clique em **ONLINE** para criar uma sala ou entrar com o código de 4 caracteres. Para publicar o servidor na nuvem com `wss://` (Fly.io em São Paulo, Render ou Railway), siga o guia completo em [server/README.md](https://www.google.com/search?q=server%2FREADME.md).

---

## Estrutura do Projeto

```text
mortal-kombate-tads/
├── index.html                  # Estrutura principal, SVGs pixel-art e scripts
├── license.md                  # Licenciamento duplo (MIT + CC BY-NC 4.0)
├── README.md                   # Documentação principal
├── server/
│   ├── server.js               # Servidor WebSocket (Node.js + ws) para salas 1v1
│   ├── package.json            # Dependências do servidor
│   ├── Dockerfile              # Imagem pronta para deploy em nuvem
│   ├── fly.toml                # Configuração Fly.io (região São Paulo - gru)
│   └── README.md               # Guia de execução local, LAN e deploy
├── css/
│   ├── style.css               # Estilos globais e suporte a tela cheia (100dvh)
│   ├── welcome.css             # Tela inicial pixel-art
│   ├── characterSelect.css     # Tela de seleção de lutadores e arenas
│   ├── online.css              # Modal e badge do modo Multiplayer Online
│   ├── touchControls.css       # D-Pad e botões circulares em cruz para celular
│   └── game.css                # Arena, HUD e layout de combate
├── js/
│   ├── main.js                 # Ponto de entrada e inicialização das telas
│   ├── gameManager.js          # Fluxo global, modos, arenas e INPUT_MAP
│   ├── welcome.js              # Lógica da tela inicial
│   ├── characterSelect.js      # Seleção de lutadores, modo, arena e online
│   ├── characterLoader.js      # Carregamento assíncrono de sprites por ação
│   ├── characterRoster.js      # Catálogo oficial dos 7 lutadores e grade (12 slots)
│   ├── fighterData.js          # Modelo de atributos de cada lutador
│   ├── roster.js               # Fallback legado de elenco
│   ├── game.js                 # Loop da partida, rounds, timer 99s e pausa
│   ├── player.js               # Máquina de estados, física e animações do lutador
│   ├── input.js                # InputManager (teclado + entradas virtuais touch)
│   ├── combat.js               # Regras de golpe, dano, hitstop e especial
│   ├── collision.js            # Hitboxes, hurtboxes e empurrão entre lutadores
│   ├── renderer.js             # Renderização no Canvas API, VFX e menu de pausa
│   ├── ui.js                   # HUD, barras de vida, especial e medalhões
│   ├── ai.js                   # Inteligência artificial da CPU (Fácil/Médio/Difícil)
│   ├── network.js              # Cliente WebSocket e sincronização Online 1v1
│   ├── touchControls.js        # Controles multi-toque para dispositivos móveis
│   ├── fullscreen.js           # Tela cheia cross-platform (PC, Android e iOS)
│   └── audio.js                # Sintetizador Web Audio (efeitos e feedback sonoro)
└── assets/
    ├── favicon.ico
    ├── README.md
    ├── cenarios/
    │   ├── biblioteca.png
    │   ├── estacionamento.png
    │   ├── estacionamento02.png
    │   └── igreja.png
    └── personagens/
        ├── README.md
        ├── sarris/
        ├── sabrina/
        ├── isac/
        ├── jamily/
        ├── izaque/
        ├── yasmim/
        └── pedro_lucas/
```

---

## Como Adicionar um Novo Personagem

1. Siga o guia em [assets/personagens/README.md](https://www.google.com/search?q=assets%2Fpersonagens%2FREADME.md) para padronizar as subpastas de animação e frames numerados (`01.png`, `02.png`, ...).
2. Adicione `portrait.png` e `preview.png` em `assets/personagens/<nome>/`.
3. Cadastre o novo lutador em [js/characterRoster.js](https://www.google.com/search?q=js%2FcharacterRoster.js) (ele ocupará automaticamente o próximo slot reservado da grade).
4. Teste todas as animações, retratos e colisões no navegador.

---

## Como Contribuir

1. Faça um **fork** do repositório.
2. Crie uma branch para sua melhoria ou correção:
   ```bash
   git checkout -b feat/minha-melhoria
   ```
3. Faça o commit seguindo o padrão semântico do projeto:
   ```bash
   git commit -m "feat: adiciona novo personagem ao elenco"
   ```
4. Envie para o seu fork (`git push origin feat/minha-melhoria`) e abra um **Pull Request**.

---

## Licença

Este projeto utiliza **licenciamento duplo**, conforme detalhado em [license.md](https://www.google.com/search?q=license.md):

- **Código-fonte (`index.html`, `js/`, `css/`, `server/`):** licenciado sob a **Licença MIT**.
- **Assets visuais e sonoros (`assets/`):** licenciados sob a **Creative Commons Atribuição-NãoComercial 4.0 Internacional ([CC BY-NC 4.0](https://www.google.com/search?q=https%3A%2F%2Fcreativecommons.org%2Flicenses%2Fby-nc%2F4.0%2Fdeed.pt-br))** — o uso comercial é proibido, exige-se atribuição aos autores e devem ser respeitados os direitos de imagem das pessoas retratadas nos personagens.
