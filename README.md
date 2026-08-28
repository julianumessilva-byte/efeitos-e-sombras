# Cards Interativos com Efeito Hover e Modo Escuro

Este projeto apresenta cartões de postagem (`<article>`) interativos com suporte a modo claro e escuro, utilizando variáveis CSS para dinamizar os efeitos de elevação (`scale`) e sombra (`box-shadow`).

## 🚀 Funcionalidades

- **Aumento Suave (Scale):** Ao passar o mouse sobre o card, ele aumenta levemente usando `transform: scale(1.02)`.
- **Efeito de Profundidade:** A sombra intensifica no modo claro (`:hover`).
- **Modo Escuro com Destaque:** No modo escuro, a sombra do card assume um tom azul brilhante (`rgba(0, 168, 255, 0.4)`) para manter o efeito de profundidade visível.
- **Alternância de Tema:** Botão simples em JavaScript para alternar entre os temas claro e escuro.

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação semântica com a tag `<article>`.
- **CSS3:** Variáveis CSS, seletor `:hover`, `transform` e `box-shadow`.
- **JavaScript:** Manipulação de classes DOM para alternar o tema.

## 📂 Como Executar

1. Clone o repositório ou baixe os arquivos.
2. Abra o arquivo `index.html` em qualquer navegador.
