<div align="center">

# 🧠 NEXUS AI

### ⚡ Trading Autonomo com Inteligencia Artificial ⚡

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![License MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-00f0ff?style=for-the-badge)

<br>

> *Landing page sci-fi estilo cockpit de nave espacial para plataforma de trading com IA.
> Interface HUD futurista com cena 3D interativa, efeitos visuais cinematograficos e animacoes fluidas.*

<br>

<!-- 📸 SCREENSHOT — substitua o caminho abaixo pela imagem real do projeto -->
<!-- ![NEXUS AI Screenshot](./screenshot.png) -->
`[ screenshot do projeto aqui ]`

<br>

[🔗 **Ver Demo ao Vivo**](https://keduz.github.io/nexus-trading-site/)

---

</div>

## 📋 Sumario

- [Sobre o Projeto](#-sobre-o-projeto)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Como Rodar Localmente](#-como-rodar-localmente)
- [Design System](#-design-system)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Licenca](#-licenca)
- [Autor](#-autor)

---

## 🎯 Sobre o Projeto

**NEXUS AI** e uma landing page premium single-page construida para apresentar uma plataforma ficticia de trading autonomo movido por inteligencia artificial. O design segue a estetica **HUD/Sci-Fi + Cyberpunk + Spatial UI**, criando uma experiencia visual imersiva que combina elementos 3D interativos com animacoes cinematograficas.

A pagina foi projetada para impressionar desde o primeiro segundo, com uma tela de carregamento estilizada como boot de sistema, cursor customizado estilo crosshair, cena 3D com orbe central pulsante e particulas orbitais, tudo renderizado em tempo real com Three.js.

---

## ✨ Features

### 🌐 3D & Visuais

| Feature | Descricao |
|---|---|
| **Orbe Central (AI Core)** | Icosaedro wireframe + shader Fresnel customizado com glow multi-camada |
| **Aneis Orbitais** | 3 aneis coloridos (cyan, magenta, gold) com rotacoes independentes |
| **Particulas Eletronicas** | 60+ particulas orbitando o nucleo com velocidades e inclinacoes aleatorias |
| **Campo Estelar** | 2.500 estrelas distribuidas em espaco 3D com parallax |
| **Data Streams** | Particulas rapidas simulando fluxo de dados em tempo real |
| **Tron Grid** | Grade wireframe no plano inferior estilo TRON |
| **Nebula de Fundo** | Textura radial procedural como fundo da cena |

### 🎨 Efeitos & Animacoes

| Feature | Descricao |
|---|---|
| **Tela de Loading** | Boot sequence com barra de progresso, porcentagem e status em tempo real |
| **Cursor Customizado** | Dot + ring + crosshair com efeito hover em magenta |
| **Scanlines** | Overlay CRT sutil com linha de scan viajante |
| **Screen Flicker** | Micro-flicker aleatorio simulando tela holografica |
| **Data Rain** | Canvas overlay estilo Matrix com caracteres caindo |
| **Glitch Text** | Efeito glitch com pseudo-elementos no titulo hero |
| **Typing Effect** | Texto digitado letra por letra na hero section |
| **Scroll Progress** | Barra de progresso gradient no topo da pagina |
| **Reveal Animations** | Elementos surgem com fade-in conforme scroll (Intersection Observer) |

### 🖥️ UI & Secoes

| Feature | Descricao |
|---|---|
| **Navbar Glassmorphism** | Barra fixa com backdrop-filter, borda gradient animada |
| **Hero Section** | Badge de status, titulo com glitch, estatisticas live, terminal de trades |
| **Features Grid** | 6 cards com icones SVG customizados, grid background e border glow |
| **Performance Section** | Grafico canvas interativo com tooltip e metricas animadas |
| **CTA Section** | Call-to-action com countdown timer e trust badges |
| **Footer Completo** | Grid de links, ticker de dados ao vivo (BTC, ETH, server status) |
| **Menu Mobile** | Hamburger animado com menu fullscreen |
| **Easter Egg** | Sequencia Konami Code ativa overlay "GOD MODE" |

### ⚡ Performance & Acessibilidade

| Feature | Descricao |
|---|---|
| **Deteccao de Hardware** | Ajuste automatico de qualidade 3D para dispositivos low-end |
| **Quality Multiplier** | Reducao de particulas/estrelas em mobile (0.4x) |
| **Pixel Ratio Cap** | Limitado a 2x para evitar sobrecarga em telas retina |
| **Reduced Motion** | Respeita `prefers-reduced-motion` para acessibilidade |
| **Responsive Design** | 3 breakpoints: desktop, tablet (1024px), mobile (768px) |
| **Passive Listeners** | Scroll listeners com `{ passive: true }` para performance |
| **Zero Dependencias** | Apenas Three.js como dependencia externa (via CDN) |

---

## 🛠️ Tech Stack

<div align="center">

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura semantica da pagina |
| **CSS3** | Estilos, animacoes, glassmorphism, gradients, grid/flexbox |
| **JavaScript (ES6+)** | Logica, animacoes, interatividade, canvas 2D |
| **Three.js r128** | Cena 3D, shaders GLSL, particulas, geometrias |
| **Google Fonts** | Orbitron, Rajdhani, Share Tech Mono |

</div>

---

## 🚀 Como Rodar Localmente

```bash
# 1. Clone o repositorio
git clone https://github.com/Keduz/nexus-trading-site.git

# 2. Entre na pasta
cd nexus-trading-site

# 3. Abra o arquivo diretamente no navegador
# Opcao A — abra manualmente:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux

# Opcao B — use um servidor local (recomendado):
npx serve .
# ou
python -m http.server 8000
# ou
php -S localhost:8000
```

> **Nota:** Nao requer `npm install` — o projeto nao possui dependencias locais. O Three.js e carregado via CDN.

---

## 🎨 Design System

### Paleta de Cores

| Cor | Variavel | Hex | Uso |
|---|---|---|---|
| 🔵 Cyan | `--cyan` | `#00f0ff` | Cor primaria, glows, borders |
| 🟣 Magenta | `--magenta` | `#ff00aa` | Cor de destaque, hover states |
| 🟡 Gold | `--gold` | `#ffd700` | Metricas especiais, badges |
| 🟢 Neon Green | `--neon-green` | `#00ff88` | Status positivo, uptime |
| ⚫ Dark 1 | `--dark-1` | `#030810` | Background principal |
| ⚫ Dark 2 | `--dark-2` | `#0a1628` | Paineis, cards |
| ⚫ Dark 3 | `--dark-3` | `#111d30` | Elementos elevados |

### Tipografia

| Fonte | Variavel | Uso |
|---|---|---|
| **Orbitron** | `--font-display` | Titulos, logo, numeros de destaque |
| **Rajdhani** | `--font-body` | Texto corrido, paragrafos, labels |
| **Share Tech Mono** | `--font-mono` | Terminal, dados, badges de status |

---

## 📁 Estrutura do Projeto

```
nexus-trading-site/
├── index.html       # Pagina principal (HTML + CSS + JS — tudo em um arquivo)
├── README.md        # Documentacao do projeto
├── LICENSE          # Licenca MIT
└── .gitignore       # Arquivos ignorados pelo Git
```

> **Arquitetura:** Single-file — todo o CSS (~1.380 linhas) e JavaScript (~880 linhas) estao embutidos no `index.html` para deploy simplificado via GitHub Pages.

---

## 📄 Licenca

Este projeto esta licenciado sob a **Licenca MIT** — veja o arquivo [LICENSE](./LICENSE) para detalhes.

---

<div align="center">

## 👨‍💻 Autor

Desenvolvido com 💜 por **[Keduz](https://github.com/Keduz)**

<br>

⭐ **Se voce gostou do projeto, deixe uma estrela!** ⭐

<br>

---

<sub>NEXUS AI v4.7.2-stable — All Systems Operational</sub>

</div>
