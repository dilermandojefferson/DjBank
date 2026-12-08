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

## Como rodar o projeto

Precisa ter o [Node.js](https://nodejs.org) instalado no computador.

Abra o terminal dentro da pasta `dj-bank-fintech` e rode:

```
npm install
```

Esse comando baixa o que o projeto precisa para funcionar. Só precisa fazer isso na primeira vez.

Depois rode:

```
npm start
```

Esse comando liga o projeto. Agora é só abrir **http://localhost:5500** no navegador para ver a tela.

Para desligar, volte no terminal e aperte **Ctrl + C**.

## Arquivos

- `index.html` - estrutura da página
- `css/styles.css` - CSS próprio do DJ Bank (logo, botões, switches, etiquetas e linha do tempo)
- `css/tailwind.css` - Tailwind CSS já compilado
- `src/input.css` e `tailwind.config.js` - usados para gerar o `tailwind.css` (as cores e a fonte do DJ Bank estão no config)
- `package.json` - lista o que o projeto precisa e o comando `npm start`
- `prints/` - imagens usadas neste README

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS 3.4
