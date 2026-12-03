# MemorySmith — Landing page

> **Sua IA, finalmente organizada.** Ensine uma vez como você trabalha. Ela escreve do seu jeito, no lugar certo, para sempre.

[![Última release](https://img.shields.io/github/v/release/PedroBaliz/MemorySmith-Site?label=release&color=ff8a2b)](https://github.com/PedroBaliz/MemorySmith-Site/releases)
[![Site no ar](https://img.shields.io/website?url=https%3A%2F%2Fmemorysmith.vercel.app&label=site&logo=vercel&up_message=no%20ar&down_message=fora%20do%20ar)](https://memorysmith.vercel.app/)
![HTML](https://img.shields.io/badge/HTML-semântico-e34f26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-puro-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sem%20framework-f7df1e?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?logo=threedotjs&logoColor=white)
![WCAG 2.2 AA](https://img.shields.io/badge/WCAG-2.2%20AA-0f56d7)

**🌐 [Abrir o site](https://memorysmith.vercel.app/)** · [Login](https://memorysmith.vercel.app/login.html) · [Releases](https://github.com/PedroBaliz/MemorySmith-Site/releases) · [Wireframe no Figma](https://www.figma.com/design/4y6bZrUmPJUHARww8hJbQ0)

![Abertura do site no desktop: o título "Sua IA, finalmente organizada." à esquerda, o logo do MemorySmith em partículas 3D à direita e, abaixo, a tela do produto com o caderno Projeto Atlas](docs/screenshots/home-desktop.png)

## O que é o MemorySmith

O MemorySmith é um serviço de **cadernos em Markdown que a sua IA lê e escreve**. Ele funciona dentro do Claude, do ChatGPT, do Grok e de qualquer cliente MCP. O problema que ele resolve: toda conversa com uma IA começa do zero. Você repete como gosta das coisas, ela salva no lugar errado e cada nota sai num formato diferente.

No MemorySmith, o próprio caderno ensina a IA a trabalhar:

| Ideia | O que faz |
|---|---|
| **Orientação** | As regras do caderno ficam escritas num só lugar. Toda conversa, em qualquer IA, começa por elas, e você não precisa repetir o pedido. |
| **Pastas que dizem o que guardam** | Cada pasta (Entrevistas, Decisões, Reuniões...) explica o que vai nela. Você fala do seu jeito e a IA sabe onde cada coisa vai. |
| **Modelos de nota** | Cada pasta tem um modelo. A IA segue o modelo, e cem notas parecem escritas pela mesma pessoa. |
| **Trilha de autoria** | Toda mudança registra a pessoa, a IA e o horário. Você vê o que a IA fez. |
| **Tudo num caderno** | Texto, planilhas, painéis de BI, Kanban e arquivos, cada coisa ligada às outras. |
| **Markdown de verdade** | Nada fica preso: você exporta quando quiser e leva tudo com você. |
| **Um endereço** | Nada para instalar. Você cola `https://mcp.memorysmith.app/mcp` no conector da sua IA, entra com a sua conta e pronto. |

## O que é este repositório

Este repositório é a **landing page** do produto: o site que apresenta o MemorySmith, explica como ele funciona e leva a pessoa a assinar. São duas páginas, a inicial (`index.html`) e a de login (`login.html`), feitas com **HTML, CSS e JavaScript puros, sem framework e sem build**.

A página inicial mostra o produto funcionando, em vez de só falar dele:

- **Abertura com demonstração:** uma janela do app mostra três momentos de um dia com o caderno "Projeto Atlas", trocando de cena sozinha ou pelas setas.
- **Fundo 3D:** o logo do MemorySmith é desenhado em partículas com Three.js. Ele se desfaz enquanto você rola a página e se junta de novo no fim.
- **Capacidades em abas:** editor, planilha, BI, projetos, drive e busca, cada uma com uma tela de exemplo.
- **Modelos da comunidade** num carrossel, **guia de conexão** com abas por IA e botão Copiar, **perguntas frequentes** com busca e **formulário de contato** validado.
- **Painel de acessibilidade** (botão azul no canto): tema claro ou escuro, quatro tamanhos de texto, fundo animado ligado ou desligado, menos animações e links sublinhados. As escolhas ficam salvas e valem nas duas páginas.
- **Acessível (WCAG 2.2 AA)** e **responsivo**, do celular ao desktop.

## Sumário

- [Site no ar](#site-no-ar)
- [Como abrir no computador](#como-abrir-no-computador)
- [Estrutura](#estrutura)
- [Seções e recursos](#seções-e-recursos)
- [Como o site foi construído, passo a passo](#como-o-site-foi-construído-passo-a-passo)
- [Acessibilidade (WCAG 2.2)](#acessibilidade-wcag-22)
- [Paleta de cores](#paleta-de-cores)
- [Dependências externas](#dependências-externas)
- [Wireframe](#wireframe)

## Site no ar

- **Página inicial:** https://memorysmith.vercel.app/
- **Login:** https://memorysmith.vercel.app/login.html
- **Versão atual:** veja a [última release](https://github.com/PedroBaliz/MemorySmith-Site/releases/latest)

O site é publicado na [Vercel](https://vercel.com/) a partir deste repositório. Cada merge no `main` vai para o ar sozinho. Como o site é estático, não precisa de build: a Vercel serve os arquivos como estão.

## Como abrir no computador

Abra o `index.html` no navegador. Para evitar restrições do navegador com arquivos locais, prefira um servidor simples:

```bash
python -m http.server 8000   # ou: npx serve .
```

Depois acesse http://localhost:8000. É preciso internet para carregar as fontes (Google Fonts) e o Three.js do fundo 3D.

## Estrutura

```
├── index.html            Página inicial: todas as seções do site
├── login.html            Página de login
├── css/
│   └── style.css         Todos os estilos: layout, temas claro/escuro, responsividade
├── js/
│   ├── a11y.js           Painel de acessibilidade e tema (usado nas duas páginas)
│   ├── main.js           Interações da página inicial
│   ├── login.js          Validação e demonstração do login
│   └── background.js     Fundo 3D com Three.js (logo em partículas)
└── assets/
    ├── logo.svg          Logo do cabeçalho, rodapé e favicon
    └── img/              Imagens do carrossel (SVG)
```

## Seções e recursos

| Recurso | Onde está |
|---|---|
| Cabeçalho fixo com menu, botão de tema e Entrar | topo das duas páginas |
| Hero com tela do produto que troca de cena a cada 14 s, com setas, pontinhos, teclado e deslizar para trocar à mão | `#hero` |
| Abas de capacidades (editor, planilha, BI, projetos, drive, busca) | `#capacidades` |
| Cartões explicativos (Orientação, pastas, modelos, trilha, Para quem, Seu de verdade) | várias seções |
| Comparação lado a lado de uma nota sem e com MemorySmith | seção Modelos de pasta |
| **Carrossel de imagens** com os modelos da comunidade | `#modelos` |
| Guia de conexão com abas por IA e botão Copiar | `#conectar` |
| **Perguntas com pesquisa e abas por tema** | `#faq` |
| **Contato com formulário validado** | `#contato` |
| **Página de login** | `login.html` |
| **Aba de acessibilidade** (tema, texto, fundo, animações, links) | botão azul no canto inferior direito |
| **Modo claro e escuro** | botão de sol/lua no cabeçalho e no painel |
| Rodapé com links | fim das duas páginas |

## Como o site foi construído, passo a passo

1. **Estrutura em HTML semântico.** Cada parte do site é uma `<section>` com um título `<h2>`, dentro de `<main>`, com `<header>` e `<footer>`. A página é toda em português (`lang="pt-BR"`).
2. **Identidade visual em variáveis CSS.** As cores, fontes e espaçamentos ficam em variáveis no `:root` de `css/style.css` (`--night`, `--paper`, `--blue`, `--orange`...). A página alterna faixas escuras (noite) e painéis claros (papel), um "momento" por rolagem.
3. **Layout responsivo.** CSS Grid e Flexbox, tamanhos com `clamp()` e regras `@media` para celular (720 px e menos), tablet e desktop.
4. **Interações em JavaScript puro** (`js/main.js`): troca de cenas do hero (com setas e deslizar), abas de capacidades, carrossel de modelos, guias de conexão e botão Copiar.
5. **Fundo 3D** (`js/background.js`): o logo desenhado em partículas com Three.js, que se desfaz ao rolar e se junta no final.
6. **Acessibilidade** (`js/a11y.js`): painel com tema claro/escuro, quatro tamanhos de texto, fundo animado (ligado ou desligado), animações reduzidas e links sublinhados. As escolhas ficam salvas no `localStorage` e valem nas duas páginas. Um script curto no `<head>` aplica a escolha antes de desenhar a página, para o tema não piscar.
7. **Modo claro.** As variáveis de cor trocam de valor com `:root[data-theme="light"]`. As telas do produto (janela do app, planilha, painel, Kanban) continuam escuras, como prints de um app de tema escuro.
8. **Carrossel** (`#modelos`): quatro imagens SVG desenhadas na paleta do site, com setas sobre a imagem, bolinhas, setas do teclado, arrastar com o dedo ou o mouse e troca automática a cada 6 s, que para de vez na primeira troca manual.
9. **Perguntas com pesquisa**: busca que ignora acentos e maiúsculas e abas Todas, Produto, Privacidade e Conta.
10. **Formulários** (contato e login): rótulos ligados a cada campo, mensagens de erro embaixo do campo, foco levado ao primeiro erro e mensagem de resultado anunciada a leitores de tela. São demonstrações: nada é enviado a um servidor.
11. **Versões no GitHub**: cada etapa acima foi registrada num commit separado. Veja o histórico com `git log` ou na aba Commits do repositório.

## Acessibilidade (WCAG 2.2)

- Contraste verificado em todos os pares de texto e fundo, nos dois temas: o texto principal passa de 15:1 e nenhum texto fica abaixo de 4,5:1 (nível AA).
- Link "Pular para o conteúdo" e foco visível em todos os controles.
- Tudo funciona pelo teclado. O painel de acessibilidade fecha com `Esc`.
- Imagens com texto alternativo e elementos decorativos com `aria-hidden`.
- Carrosséis sem botão de pausa: a troca automática para com o mouse ou o foco em cima, com menos movimento e de vez na primeira troca manual (critério 2.2.2), e o slide atual é anunciado.
- Respeita a preferência do sistema por menos movimento (`prefers-reduced-motion`).

## Paleta de cores

| Cor | Hex | Uso |
|---|---|---|
| Noite | `#0b1220` | Fundo do tema escuro |
| Papel | `#edefec` | Painéis claros |
| Tinta | `#0e1526` | Texto sobre fundos claros |
| Azul | `#0f56d7` / `#4c8dff` | Cor principal da marca, links, balões |
| Laranja | `#ff8a2b` / `#ff9a45` | Ações e destaques (botões, palavra em gradiente) |
| Verde | `#16a34a` / `#34c97a` | Confirmações e ligações entre notas |

## Dependências externas

- [Three.js r128](https://threejs.org/), via cdnjs, para o fundo 3D
- Google Fonts: Inter, Space Grotesk e JetBrains Mono


## Wireframe

Antes do código, o site foi planejado num wireframe de baixa fidelidade feito no Figma ([abrir o arquivo no Figma](https://www.figma.com/design/4y6bZrUmPJUHARww8hJbQ0)). As imagens exportadas ficam em `docs/wireframe/` e também estão na release [v0.1.0 · Wireframe](https://github.com/PedroBaliz/MemorySmith-Site/releases/tag/v0.1.0).

| Tela | Arquivo |
|---|---|
| Home · Desktop (1440 px): as 12 seções da página inicial | [01-home-desktop.png](docs/wireframe/01-home-desktop.png) |
| Login · Desktop (1440 px) | [02-login-desktop.png](docs/wireframe/02-login-desktop.png) |
| Home · Mobile (390 px) | [03-home-mobile.png](docs/wireframe/03-home-mobile.png) |
| Painel de acessibilidade aberto | [04-painel-acessibilidade.png](docs/wireframe/04-painel-acessibilidade.png) |
| Componentes do wireframe (botões, abas, campo, cartão, imagem) | [05-componentes.png](docs/wireframe/05-componentes.png) |

![Wireframe da página de login](docs/wireframe/02-login-desktop.png)
