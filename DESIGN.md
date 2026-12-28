---
name: Vértice Contabilidade
description: Contabilidade próxima, negócios em evolução.
colors:
  navy: "#0a1a2f"
  blue: "#0f67c6"
  blue-hover: "#0b52a0"
  sky: "#29a3f5"
  tint: "#eef6fd"
  ink: "#13233c"
  muted: "#4b5c76"
  line: "#d8e5f2"
  surface: "#ffffff"
typography:
  display:
    fontFamily: "Manrope, system-ui, sans-serif"
    fontSize: "clamp(2.3rem, 6vw, 4.4rem)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Manrope, system-ui, sans-serif"
    fontSize: "clamp(1.8rem, 3.6vw, 2.6rem)"
    fontWeight: 800
    lineHeight: 1.15
  body:
    fontFamily: "Manrope, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 500
    lineHeight: 1.65
rounded:
  input: "12px"
  button: "14px"
  card: "20px"
  chat: "28px"
spacing:
  gap: "20px"
  section: "96px"
  section-mobile: "68px"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.surface}"
    rounded: "{rounded.button}"
    padding: "13px 26px"
  button-primary-hover:
    backgroundColor: "{colors.blue-hover}"
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "28px"
---

# Design System: Vértice Contabilidade

## Overview

Padrão do setor, escolhido pelo cliente, feito para ser acolhedor e claro: fundo branco, faixas azuis, cantos arredondados e linguagem de conversa. Referências de acabamento: Conta Azul e Agilize. Nada de tom corporativo distante.

## Colors

- **Azul Vértice** (`blue`): ações, links, ícones e a faixa de contato.
- **Céu** (`sky`): foco, marcadores e o traço claro do V.
- **Azul profundo** (`navy`): títulos, Reforma Tributária e rodapé.
- **Névoa** (`tint`): faixas que separam blocos.

## Typography

Manrope (Google Fonts, carregada do Google) em 500, 700 e 800. Títulos centralizados nas seções de lista; alinhados à esquerda nas seções em duas colunas.

## Layout

Largura máxima de 1120px. Quebras em 960px, 720px e 460px.

## Elevation & Depth

Quase plano. Sombra suave e deslocada somente no chat, no aviso de cookies, no botão flutuante e no hover dos cartões.

## Shapes

Raios de 12px (campos), 14px (botões), 20px (cartões e formulário) e 28px (chat). Ícones de traço único.

## Components

Botões primário, secundário (contorno azul) e claro (sobre azul profundo). Cartões de entrada com ícone ao lado do título. Lista de serviços em linhas divididas. Conversa ilustrativa sempre rotulada. Aviso de cookies no canto inferior esquerdo.

## Do's and Don'ts

### Do:
- **Do** usar o V e os azuis da marca.
- **Do** rotular exemplos como ilustrativos.
- **Do** atualizar o aviso de cookies e a política antes de adicionar análise ou anúncios.

### Don't:
- **Don't** usar tom frio ou formal demais.
- **Don't** inventar números, depoimentos ou fotos de equipe.
- **Don't** colocar rótulos pequenos acima dos títulos.
