# DJ Bank - Tela de Permissões de operação (Inicialmente)

Atividade da FIAP: recriar uma das telas do projeto Fintech usando HTML, CSS e Tailwind CSS.

O DJ Bank é a minha fintech do projeto. Inicialmente temos a tela do backoffice onde a equipe define quais operações cada conta pode fazer (Pix In, Pix Out, TED In e TED Out). A tela escolhida foi a de **Permissões de operação**.

## Como rodar o projeto

Precisa ter o [Node.js](https://nodejs.org) (versão 18 ou mais nova) instalado no computador.

Abra o terminal, baixe o projeto e entre na pasta:

```
git clone https://github.com/dilermandojefferson/DjBank.git
cd DjBank
```
Depois rode:
```
npm install
```
Esse comando baixa todas as dependências do projeto para a pasta `node_modules`.

Depois rode:
```
npm start
```

## Arquivos

- `index.html` - estrutura da página
- `css/styles.css` - CSS próprio do DJ Bank (logo, botões, switches, etiquetas e linha do tempo)
- `css/tailwind.css` - Tailwind CSS já compilado
- `src/input.css` e `tailwind.config.js` - usados para gerar o `tailwind.css` (as cores e a fonte do DJ Bank estão no config)
- `package.json` - lista as dependências do projeto, a versão do Node e o comando `npm start`

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS 3.4
