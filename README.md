# Minha Biblioteca

Sistema web em página única (`index.html`) hospedado no GitHub Pages.
Os dados ficam em `data/livros.json`, no próprio repositório, sem banco de dados.
O repositório privado `caiquepedasilva/biblioteca-dados` guarda apenas uma cópia de backup.

## Publicar
1. Crie um repositório (ex.: `biblioteca`) e envie `index.html`, `data/livros.json` e este README para a branch `main`.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Acesse `https://SEU-USUARIO.github.io/biblioteca/`.

## Permitir salvar pela página
1. GitHub > Settings > Developer settings > **Personal access tokens > Fine-grained tokens > Generate new token**.
2. Em **Repository access**, escolha **Only select repositories** e marque só o repositório da biblioteca.
3. Em **Permissions > Repository permissions**, defina **Contents: Read and write**.
4. Na página, clique em ⚙, cole o token e salve a configuração. O token fica só no navegador.

Cada clique em **Salvar** gera um commit com a mensagem `chore: atualiza biblioteca (N livros)`.
Qualquer pessoa com o link vê a biblioteca; só quem tem o token consegue salvar.

## Backup
- Use ⚙ > Exportar JSON e guarde uma cópia em `biblioteca-dados` (privado).

## Observações
- Repositório público = biblioteca pública. Repositório privado com Pages exige plano pago do GitHub.
- Depois de salvar, o GitHub Pages leva cerca de 1 minuto para republicar. A página, com o token, lê direto pela API e sempre mostra a versão mais recente.
