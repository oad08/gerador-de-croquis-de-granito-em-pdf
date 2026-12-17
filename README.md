# HD Marmoraria - Designer

Gerador de croquis de granito em PDF.

App de uma página (`index.html`) para marmoraria. Você entra com as medidas da peça e ele desenha o croqui cotado e gera um PDF A4 paisagem.

## O que faz

- **Bancada:** comprimento, largura e espessura (em cm).
- **Rodabanca** (sobre a bancada): altura, espessura e lados (fundo, lateral esquerda, lateral direita).
- **Testeira** (sob a bancada): altura, espessura e lados (frente, lateral esquerda, lateral direita).
- **Recortes e aberturas:** cuba (com altura), cooktop, recorte retangular, furo de torneira e furo. A posição é medida a partir da borda esquerda e da frente.
- **Vistas** no 1º diedro (NBR 10067): frontal, lateral esquerda e planta, com cotas encadeadas.
- **Lista de peças** com área em m² e carimbo com a logo da HD Marmoraria, cliente, obra, peça, material, observações, data, escala e folha.
- **Várias peças por projeto:** uma folha do PDF para cada peça.

## Como usar

Abra o `index.html` no navegador. O PDF é gerado com [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, carregado do cdnjs.

O botão **Baixar PDF** usa a função de download dos artifacts do claude.ai (`claude.use("downloads")`). Abrindo o arquivo direto no navegador, fora do claude.ai, a prévia funciona, mas o botão avisa que o download não está disponível.

Os dados digitados ficam salvos no `localStorage` do navegador.
