# Disponibilidade da Equipe

Painel que mostra quem da equipe está livre ou ocupado, com visão de hoje,
semana e mês — usando os calendários do Google Calendar de cada pessoa.

## Como funciona

- **Você (admin)** faz login uma única vez em `/login`, autorizando o site a
  ler os calendários da equipe (a mesma visão que você já tem na sua conta
  Google).
- A partir daí, qualquer pessoa da equipe pode acessar o link principal do
  site (`/`) **sem precisar fazer login** — é uma visão somente leitura.
- Os dados são buscados em tempo real do Google Calendar a cada visita
  (não ficam "congelados").

## Passo a passo para publicar (deploy)

### 1. Criar as credenciais no Google Cloud Console

1. Acesse console.cloud.google.com e crie um novo projeto (ex:
   "Disponibilidade Equipe").
2. No menu lateral, vá em **APIs e Serviços -> Biblioteca**, busque por
   **Google Calendar API** e clique em **Ativar**.
3. Vá em **APIs e Serviços -> Tela de consentimento OAuth**:
   - Tipo de usuário: **Interno** (se sua organização usa Google Workspace)
     ou **Externo** se não usar.
   - Preencha nome do app, e-mail de suporte, etc.
4. Vá em **APIs e Serviços -> Credenciais -> Criar credenciais -> ID do
   cliente OAuth**:
   - Tipo de aplicativo: **Aplicativo da Web**.
   - **Origens JavaScript autorizadas**: adicione a URL do seu site (ex:
     `https://disponibilidade-equipe.vercel.app`). Para testes locais,
     adicione também `http://localhost:3000`.
   - **URIs de redirecionamento autorizados**: adicione
     `https://disponibilidade-equipe.vercel.app/api/auth/callback/google`
     (troque pelo seu domínio depois do deploy) e, para testes locais,
     `http://localhost:3000/api/auth/callback/google`.
5. Copie o **Client ID** e o **Client Secret** gerados -- vai precisar deles
   no passo 3.

### 2. Criar o projeto no Vercel

1. Acesse vercel.com e crie uma conta gratuita (pode entrar com GitHub).
2. Suba este projeto para um repositório no GitHub (ou peça para alguém
   técnico fazer isso por você).
3. No painel do Vercel, clique em **Add New -> Project** e selecione o
   repositório.
4. Em **Storage**, adicione um banco **KV** (Vercel KV / Upstash Redis) ao
   projeto -- é gratuito no plano hobby. Isso vai gerar automaticamente as
   variáveis `KV_REST_API_URL` e `KV_REST_API_TOKEN`.

### 3. Configurar as variáveis de ambiente no Vercel

Em **Settings -> Environment Variables**, adicione:

| Nome | Valor |
|---|---|
| `GOOGLE_CLIENT_ID` | gerado no passo 1 |
| `GOOGLE_CLIENT_SECRET` | gerado no passo 1 |
| `NEXTAUTH_SECRET` | gere com `openssl rand -base64 32` (ou peça para o Claude gerar) |
| `NEXTAUTH_URL` | a URL final do site, ex: `https://disponibilidade-equipe.vercel.app` |
| `ALLOWED_ADMIN_EMAILS` | seu e-mail (ex: `gnicolini@topconsuite.com`) |

As variáveis `KV_REST_API_URL` e `KV_REST_API_TOKEN` já são preenchidas
automaticamente pelo Vercel ao conectar o banco KV.

### 4. Fazer o deploy

Clique em **Deploy** no Vercel. Após terminar, você terá uma URL pública.

### 5. Conectar sua conta Google (uma única vez)

1. Acesse `https://SEU-SITE.vercel.app/login`.
2. Clique em **Entrar com Google** e autorize o acesso de leitura aos
   calendários.
3. Pronto -- o painel principal (`/`) já vai conseguir buscar a
   disponibilidade de todos.

### 6. Compartilhar com a equipe

Basta enviar o link principal (`https://SEU-SITE.vercel.app`) -- não
precisam fazer login, só visualizar.

## Editando a lista da equipe

Para adicionar, remover ou renomear pessoas, edite o arquivo
`lib/team.ts`.

## Observações importantes

- Se o **refresh token expirar ou for revogado** (ex: troca de senha,
  revogação manual de acesso no Google), será preciso refazer o login em
  `/login`.
- O painel usa o endpoint `freebusy` do Google, que mostra **apenas
  horários ocupados/livres** -- não exibe títulos ou detalhes das reuniões
  de ninguém, preservando a privacidade da equipe.
- Horário de exibição padrão: 07h-19h. Para mudar, edite as constantes
  `WORK_START_HOUR` e `WORK_END_HOUR` em `lib/time.ts`.
