# HD Marmoraria - Designer

Gerador de croquis de granito em PDF.

App de uma página (`index.html`) para marmoraria. Você entra com as medidas da peça e ele desenha o croqui cotado e gera um PDF A4 paisagem.

## O que faz

- **Bancada ou tampo:** formato retangular, redondo (diâmetro) ou oval (comprimento × largura), e espessura (em cm). Tampo redondo ou oval pode ter testeira curva em volta, calculada pelo perímetro.
- **Rodabanca** (sobre a bancada): altura, espessura e lados (fundo, lateral esquerda, lateral direita).
- **Testeira** (sob a bancada): altura, espessura e lados (frente, lateral esquerda, lateral direita).
- **Recortes e aberturas:** cuba retangular, redonda ou oval (com altura), cooktop, recorte retangular, furo de torneira e furo. A posição é medida a partir da borda esquerda e da frente: até a beirada nos retangulares, até o centro nos redondos e ovais.
- **Vistas** no 1º diedro (NBR 10067): frontal, lateral esquerda e planta, com cotas encadeadas.
- **Lista de peças** com área em m² e carimbo com a logo da HD Marmoraria, cliente, obra, peça, material, observações, data, escala e folha.
- **Várias peças por projeto:** uma folha do PDF para cada peça.

## Como usar

### Pelo site

Abra https://oad08.github.io/gerador-de-croquis-de-granito-em-pdf/ em qualquer navegador. Não precisa de login.

Dá para instalar como aplicativo, com a logo da HD Marmoraria como ícone. No Chrome: ⋮ → Transmitir, salvar e compartilhar → Instalar página como app. No Edge: … → Aplicativos → Instalar este site como um aplicativo. No celular: Adicionar à tela inicial. Depois da primeira visita, o app abre mesmo sem internet.

### No claude.ai

Abra o link do app com a sua conta do claude.ai. O botão **Baixar PDF** pede confirmação e salva o arquivo.

### No computador, sem o claude.ai

1. No GitHub, clique em **Code → Download ZIP** e extraia a pasta.
2. Dê dois cliques no `index.html`. Ele abre no navegador.
3. Use normalmente. O botão **Baixar PDF** salva o arquivo na pasta de downloads.

Mantenha o `index.html` e o `jspdf.umd.min.js` na mesma pasta: assim o app funciona até sem internet. Se o `jspdf.umd.min.js` faltar, o app busca a biblioteca no cdnjs.

Os dados digitados ficam salvos no próprio navegador (`localStorage`), separados em cada computador e navegador.

## Arquivos

- `index.html`: o app inteiro, com a logo embutida.
- `manifest.webmanifest`, `icons/`, `sw.js`: deixam o site instalável como app e funcionando sem internet.
- `jspdf.umd.min.js`: [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 (licença MIT), que gera o PDF.
