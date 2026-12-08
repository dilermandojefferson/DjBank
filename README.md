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

### Opção 1: abrir direto no navegador

É só dar dois cliques no arquivo `index.html`. Não precisa instalar nada nem estar conectado na internet, porque o Tailwind já está compilado no arquivo `css/tailwind.css`.

### Opção 2: rodar pelo terminal

Precisa ter o [Node.js](https://nodejs.org) instalado.

1. Abra o terminal dentro da pasta `dj-bank-fintech`, que é onde está o arquivo `package.json` (no VS Code: menu **Terminal > New Terminal**). Se o terminal abrir em outra pasta, entre nela com:

   ```
   cd dj-bank-fintech
   ```

2. Instale as dependências (só na primeira vez):

   ```
   npm install
   ```

3. Suba o projeto:

   ```
   npm start
   ```

4. Abra no navegador o endereço **http://localhost:5500**
5. Para parar, volte no terminal e aperte **Ctrl + C**.

Dica: se no Mac a página abrir sem cores pela opção 1, é o navegador sem permissão para ler a pasta. Pela opção 2 funciona normal.

### Comandos

| Comando | O que faz |
| --- | --- |
| `npm start` | sobe a página em http://localhost:5500 |
| `npm run dev` | recompila o `tailwind.css` sozinho enquanto o HTML é editado |
| `npm run build` | gera a versão final do `tailwind.css` |

## Arquivos

- `index.html` - estrutura da página
- `css/styles.css` - CSS próprio do DJ Bank (logo, botões, switches, etiquetas e linha do tempo)
- `css/tailwind.css` - Tailwind CSS já compilado
- `src/input.css` e `tailwind.config.js` - usados para gerar o `tailwind.css` (as cores e a fonte do DJ Bank estão no config)
- `package.json` - comandos do projeto (`npm start`, `npm run build`)
- `prints/` - imagens usadas neste README

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS 3.4
