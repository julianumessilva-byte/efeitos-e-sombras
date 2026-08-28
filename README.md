<!-- README.md -->
# Cartões de Postagem Interativos com CSS Transitions e Dark Mode

Este repositório contém o código de uma interface responsiva de cartões de artigos (`<article>`). O projeto implementa microinterações de feedback visual através de CSS, além de um sistema dinâmico de alteração de tema (Modo Claro / Modo Escuro).

## 📌 Principais Destaques do Projeto

### 1. Efeito Hover Dinâmico (`transform: scale`)
Ao passar o ponteiro do mouse sobre cada um dos cards de postagem, o elemento sofre uma leve ampliação proporcional através da propriedade `transform: scale(1.02)`. A animação é controlada via `transition`, garantindo movimento fluido.

### 2. Sombra Adaptativa (`box-shadow`)
Para garantir uma boa percepção de profundidade em diferentes temas visuais:
- **No Modo Claro:** A sombra ganha mais intensidade de opacidade no `:hover`.
- **No Modo Escuro:** A sombra adquire um tom azul brilhante (`rgba(0, 168, 255, 0.35)`), fazendo com que o efeito de elevação continue nítido mesmo sobre um fundo totalmente escuro.

### 3. Variáveis CSS (`:root`)
Todas as cores do sistema, fundos, textos e sombras utilizam variáveis personalizadas para facilitar a alteração rápida de temas sem duplicação de regras no CSS.

---

## 💻 Tecnologias Utilizadas

- **HTML5:** Estrutura semântica utilizando `<header>`, `<main>`, `<article>` e `<footer>`.
- **CSS3:** Flexbox, Custom Properties (Variáveis CSS), `:hover`, `transform` e `box-shadow`.
- **JavaScript:** Manipulação do DOM para controle do estado do Modo Escuro.

---

## 📂 Como Utilizar no seu Computador

1. Baixe os arquivos do repositório ou faça o clone via terminal:
   ```bash
   git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)
