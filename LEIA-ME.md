# Agro Control – passo a passo (bem simples)

Você vai precisar de: uma conta Google e o computador. Tudo é grátis.

## Passo 1 – Criar o projeto
1. Entre em https://console.firebase.google.com e faça login com sua conta Google.
2. Clique em **Criar um projeto**, dê o nome **agro-control** e clique em continuar até terminar (pode desligar o Google Analytics).

## Passo 2 – Pegar os dados do projeto
1. Na tela inicial do projeto, clique no ícone **</>** (Web).
2. Dê o apelido "agro-control" e clique em **Registrar app**.
3. Vai aparecer um bloco com `const firebaseConfig = { ... }`. Copie só o que está entre as chaves.
4. Abra o arquivo **index.html** no Bloco de Notas, procure `COLE_AQUI` (fica quase no fim) e troque cada `COLE_AQUI` pelo valor certo (apiKey, authDomain, projectId...). Salve.

## Passo 3 – Ligar o login
1. No menu da esquerda: **Criação > Authentication > Vamos começar**.
2. Em **Método de login**, ative **Google** (escolha seu e-mail de suporte e salve).
3. Ative também **E-mail/senha**.

## Passo 4 – Criar o banco de dados
1. No menu: **Criação > Firestore Database > Criar banco de dados**.
2. Escolha o local **southamerica-east1 (São Paulo)** e o modo **produção**.
3. Abra a aba **Regras**, apague tudo, cole o conteúdo do arquivo **firestore.rules** e clique em **Publicar**.
   (Essas regras garantem que cada pessoa só vê os próprios dados.)

## Passo 5 – Colocar o site no ar
1. Instale o Node.js em https://nodejs.org (versão LTS).
2. Abra o **Prompt de Comando** dentro da pasta do projeto e rode, um por vez:
   - `npm install -g firebase-tools`
   - `firebase login`
   - `firebase use --add` (escolha o projeto agro-control)
   - `firebase deploy --only hosting`
3. No final aparece o endereço do site (algo como agro-control.web.app). Esse é o link para abrir no celular e mandar para a banca.

## Se algo der errado
- **"Este endereço ainda não foi autorizado"**: em Authentication > Configurações > Domínios autorizados, adicione o endereço do seu site.
- **"Sem permissão"**: faltou publicar as regras do Passo 4.
- Abrir o index.html direto no computador (duplo clique) não faz o login funcionar. Teste sempre pelo endereço do site.
