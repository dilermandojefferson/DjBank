# DJ Bank - Tela de Permissões de operação

Atividade da FIAP (Análise e Desenvolvimento de Sistemas): recriar uma das telas do projeto Fintech usando HTML, CSS e Tailwind CSS.

O DJ Bank é uma fintech fictícia. O sistema é um backoffice onde a equipe define quais operações cada conta pode fazer (Pix In, Pix Out, TED In e TED Out). A tela escolhida foi a de **Permissões de operação**.

**Aluno:** Dilermando Jefferson Silva de Souza (RM576500)

## Prints

Desktop:

![Tela no desktop](prints/desktop.png)

Celular:

<img src="prints/mobile.png" alt="Tela no celular" width="320">

## O que tem na tela

- Dados da conta 00123-4 (conta escrow com condição contratual pendente)
- As quatro operações, cada uma com o selo **Permitido** (verde) ou **Bloqueado** (vermelho)
- Histórico de alterações, que funciona como registro de auditoria
- Layout responsivo: no celular o menu lateral vira uma barra no topo

A tela não usa JavaScript. Os botões de liga/desliga são só visuais, feitos com CSS.

## Como abrir

É só abrir o arquivo `index.html` no navegador. Não precisa instalar nada nem estar conectado na internet, porque o Tailwind já está compilado no arquivo `css/tailwind.css`.

## Arquivos

- `index.html` - estrutura da página
- `css/styles.css` - CSS próprio do DJ Bank (logo, botões, switches, etiquetas e linha do tempo)
- `css/tailwind.css` - Tailwind CSS já compilado
- `src/input.css` e `tailwind.config.js` - usados para gerar o `tailwind.css` (as cores e a fonte do DJ Bank estão no config)
- `prints/` - imagens usadas neste README

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS 3.4

## Gerar o tailwind.css de novo

Só é preciso se alguma classe do HTML for alterada:

```
npm install
npm run build
```
