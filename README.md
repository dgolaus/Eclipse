# 🎯 Desafio Alura: Modal com Fundo Escurecido (Overlay)

Este projeto foi desenvolvido como parte de um desafio da **Alura** para aprimorar a experiência do usuário **(UX/UI)** ao interagir com janelas modais. O objetivo principal é destacar o conteúdo do modal criando um **fundo escurecido (overlay)** que foca a atenção do usuário e mantém a legibilidade da página de fundo.

---

## 🚀 O Desafio

A missão consistia em:

1. Aprimorar o comportamento do modal criando um fundo que destaque o conteúdo exibido.
2. Criar um elemento que envolva todo o conteúdo da página (fundo/overlay).
3. Aplicar um estilo que escureça o fundo quando o modal estiver visível.
4. Garantir que o modal fique acima desse fundo (`z-index`).
5. Ajustar a transparência para manter a legibilidade do conteúdo que está por trás.

---

## ✨ Funcionalidades Adicionais

Para deixar o projeto ainda mais completo para o portfólio, foram adicionados alguns recursos extras:

- **Controle de Opacidade em Tempo Real:** Um slider dentro do modal que permite testar e ajustar diferentes níveis de transparência do fundo instantaneamente.
- **Acessibilidade Completa:** O modal fecha automaticamente ao clicar fora dele (no fundo escuro) ou ao pressionar a tecla `ESC` no teclado.
- **Transições Suaves:** Efeito visual de *fade-in* (surgimento gradual) tanto para o fundo quanto para o modal.
- **Design Responsivo:** Visual moderno construído com **Tailwind CSS** que se adapta perfeitamente a computadores, tablets e celulares.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estruturação semântica dos elementos |
| **Tailwind CSS** | Estilização rápida, moderna e responsiva |
| **JavaScript (Vanilla)** | Lógica de manipulação do DOM para abertura, fechamento e controle de opacidade |

---

## 📂 Estrutura de Código Importante

O segredo deste desafio está na **ordem das camadas** utilizando CSS. Veja como foi estruturado o arquivo `index.html`:

```html
