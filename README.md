# Minha Biblioteca

Sistema web em página única (`index.html`) hospedado no GitHub Pages.
Os dados ficam em `data/livros.json` no repositório **privado** `caiquepedasilva/biblioteca-dados`, sem banco de dados.
Este repositório (público) contém apenas a página.

## Publicar a página
1. Envie `index.html` e este README para a branch `main` deste repositório.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Acesse `https://SEU-USUARIO.github.io/biblioteca/`.

## Configurar a leitura e o salvamento
1. GitHub > Settings > Developer settings > **Personal access tokens > Fine-grained tokens > Generate new token**.
2. Em **Repository access**, escolha **Only select repositories** e marque só o repositório de dados (`biblioteca-dados`).
3. Em **Permissions > Repository permissions**, defina **Contents: Read and write**.
4. Na página, clique em ⚙ e informe: dono `caiquepedasilva`, repositório `biblioteca-dados`, branch `main`, caminho `data/livros.json` e o token. O token fica só no navegador.

Como os dados são privados, a página só mostra os livros com o token configurado.
Cada clique em **Salvar** gera um commit em `biblioteca-dados` com a mensagem `chore: atualiza biblioteca (N livros)`.

## Observações
- A página lê direto pela API do GitHub e sempre mostra a versão mais recente dos dados.
- Use ⚙ > Exportar JSON para fazer backup.
