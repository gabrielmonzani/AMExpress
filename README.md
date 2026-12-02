# AMexpress — Montagem de Móveis, Móveis Planejados e Entregas de Moto

Página web profissional desenvolvida para a **AMexpress** (de Allison Manini), voltada à divulgação de serviços de montagem de móveis, montagem de móveis planejados e entregas rápidas de moto, com acesso direto a orçamento, agendamento e canais de contato.

## ✨ Visão Geral e Funcionalidades

A aplicação foi construída como uma página única (`HTML` + `CSS` + `JavaScript` puro) com foco em navegação visual, responsividade e conversão:

* **Palco 3D Interativo (`#stage` / `#rig`):** Exibição em perspectiva com suporte a arrastar (`grab`/`grabbing`), rolagem e setas do teclado, além de efeito de brilho (`sheen`) nos cartões.
* **Modos de Visualização Alternativos:** Além da exibição principal no palco, o usuário pode alternar para **Grade** e **Lista** em camadas sobrepostas (`.ov`).
* **Ampliação de Imagens (Lightbox):** Clique nas fotos para abrir em tela ampliada com navegação entre anterior e próxima.
* **Abas de Informações:**
  * **Sobre:** Apresentação dos serviços, regiões atendidas (Grande Campinas, Grande São Paulo, Alto Tietê e Vale do Paraíba) e formas de pagamento (Pix, dinheiro, cartão de crédito e débito)[cite: 18].
  * **Contato:** Links rápidos para WhatsApp, agendamento online, Instagram, Facebook e ligação direta, com fallback (`#toast`) caso o ambiente bloqueie a abertura de links externos[cite: 18].
* **Acessibilidade e Preferências:** Suporte a `:focus-visible`, atributos ARIA (`aria-live`, `aria-pressed`, `role="dialog"`, `role="alert"`) e respeito a `prefers-reduced-motion`[cite: 18].

## 🛠️ Tecnologias Utilizadas

* **HTML5** (estrutura semântica, SVG inline com gradientes e `<symbol>` reutilizável)[cite: 18]
* **CSS3** (variáveis CSS, Grid e Flexbox layout, `perspective` / `transform-3d`, `clamp()`, media queries e suporte a `safe-area-inset`)[cite: 18]
* **JavaScript (Vanilla JS)** (controle de estado, interações de arraste/navegação, lightbox, grade/lista e modal de fallback de links)[cite: 18]
* **Google Fonts:** *Archivo* e *Montserrat*[cite: 18]

## 📂 Estrutura do Projeto

Como todo o código e os ativos visuais estão reunidos no arquivo HTML fornecido, a estrutura básica é:

```text
.
└── amexpress-profissional (3).html   # Estrutura, estilos, scripts e imagens em Base64
