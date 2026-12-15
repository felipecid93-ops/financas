# Minhas finanças: como instalar

O app funciona no iPhone e no Android. Ele salva os dados em dois lugares:

- No aparelho, para abrir rápido e funcionar sem internet.
- Numa planilha do seu Google Drive chamada **Minhas finanças - dados**.

Faça os passos 1 e 2 uma vez, num computador. Eles levam uns 20 minutos.

## Passo 1: publicar o app no GitHub Pages (grátis)

1. Crie uma conta em https://github.com. Anote o seu nome de usuário.
2. Toque em **New repository**. Use o nome `financas`. Marque **Public**. Toque em **Create repository**.
3. Toque em **uploading an existing file**. Arraste TODOS os arquivos desta pasta, sem a pasta em volta. Toque em **Commit changes**.
4. Abra **Settings → Pages**. Em **Branch**, escolha `main` e `/ (root)`. Toque em **Save**.
5. Espere 1 a 2 minutos. O endereço do app fica assim:
   `https://SEU-USUARIO.github.io/financas/`

## Passo 2: criar o ID do cliente no Google Cloud (grátis)

1. Abra https://console.cloud.google.com e entre com a sua conta Google.
2. Crie um projeto novo. Use o nome `Minhas financas`.
3. Abra **APIs e serviços → Biblioteca**. Ative a **Google Sheets API**. Depois ative a **Google Drive API**.
4. Abra **Google Auth Platform** (ou **Tela de consentimento OAuth**). Toque em **Começar**.
   - Nome do app: `Minhas finanças`. E-mail de suporte: o seu.
   - Público: **Externo**.
   - Em **Público-alvo → Usuários de teste**, adicione o seu e-mail do Google.
5. Abra **Clientes → Criar cliente**.
   - Tipo: **Aplicativo da Web**.
   - **Origens JavaScript autorizadas**: `https://SEU-USUARIO.github.io`
   - **URIs de redirecionamento autorizados**: `https://SEU-USUARIO.github.io/financas/`
     (com a barra no final)
   - Toque em **Criar**. Copie o **ID do cliente**. Ele termina em `.apps.googleusercontent.com`.
6. No GitHub, abra o arquivo `config.js`. Toque no lápis. Cole o ID entre as aspas:
   `window.GOOGLE_CLIENT_ID = "123...apps.googleusercontent.com";`
   Toque em **Commit changes**.

Se você pular o passo 6, o app pede o ID na primeira vez que abrir em cada aparelho.

## Passo 3: instalar no celular

- **iPhone:** abra o endereço no **Safari**. Toque em **Compartilhar → Adicionar à Tela de Início**.
- **Android:** abra o endereço no **Chrome**. Toque no menu **⋮ → Instalar app**.

Abra o app e toque em **Entrar com Google**. O Google mostra o aviso "o Google não verificou este app". Isso é normal para um app pessoal. Toque em **Avançado → Acessar Minhas finanças**.

## Trazer os dados do app antigo (dentro do Claude)

1. No app antigo, abra **Ajustes → Copiar backup**.
2. No app novo, abra **Ajustes**. Cole o texto em **Colar um backup**. Toque em **Importar**.

## Por que os dados não se perdem

- A planilha fica no SEU Google Drive. Ela não depende do app.
- O app lê cada coluna pelo nome. Uma versão nova do app pode ganhar colunas novas, e as antigas continuam lá.
- Um lançamento apagado fica marcado como `excluido = sim` na planilha. Ele não some de vez.
- Para atualizar o app, troque só os arquivos no GitHub. Não apague a planilha.

## Avisos

- Faça as mudanças pelo app. O app regrava a aba **Lancamentos** a cada sincronização.
  Uma linha nova digitada direto na planilha, com `data` e `valor`, entra no app como gasto.
- O acesso ao Google dura cerca de 1 hora. Depois disso, o app renova sozinho ao abrir.
  Se pedir, toque em **toque para reconectar**.
- O app só vê os arquivos que ele mesmo cria no seu Drive.
