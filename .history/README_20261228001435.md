# Sistema de Cardápio Digital, Pedidos e Relatórios (Multi-Tenant)

Plataforma web multi-tenant para restaurantes e espetinhos, com cardápio digital, fluxo de pedidos integrado ao **WhatsApp**, controle de estoque crítico, autenticação JWT no painel administrativo e relatórios por **WhatsApp** ou **E-mail**.

## Funcionalidades

### Cliente (Cardápio e Pedido)
- **Cardápio digital responsivo** com escolha de itens e complementos (ex.: Farofa e Vinagrete).
- **Modalidade de pedido (`Entrega` ou `Retira`):**
  - **Entrega:** calcula/aplica a taxa de entrega para o endereço informado.
  - **Retira:** cliente retira na loja com isenção da taxa de entrega.
- **Campo de observações** com limite de **90 caracteres**.
- **Finalização integrada ao WhatsApp** com resumo estruturado do pedido e suporte a chave Pix configurável.

### Painel / Lojista (Relatórios, Gestão e Segurança)
- **Autenticação administrativa:** login em `POST /admin/login` com verificação de `ADMIN_USER` e hash `bcrypt` em `ADMIN_PASS_HASH`, emitindo JWT assinado com `JWT_SECRET` (validade de 12h).
- **Proteção de rotas:** rotas administrativas (como envio de relatórios por e-mail) protegidas pelo middleware `exigirAdmin`.
- **Consulta de pedidos detalhados por período** (`inicio` e `fim`) filtrados por loja (`ID_CLIENTE`).
- **Formatação resiliente de itens:** `formatarItensPedidoRelatorio` aceita arrays, objetos de quantidades e strings JSON (com fallback para `'Itens não informados'`).
- **Normalização de complementos:** `flagAtiva` + `obterComplementosPedido` tratam valores como `true`, `1`, `'sim'`, `'true'`, `'1'` sem falsos positivos.
- **Estado de sessão do relatório:** mantém `ultimosPedidosRelatorio`, `dataInicioRelatorio`, `dataFimRelatorio` e `textoZapCompleto` sincronizados.
- **Envio duplo de relatórios:** `enviarRelatorio('whatsapp' | 'email')` compartilha via `wa.me` ou dispara por e-mail via `POST /api/relatorios/enviar-email`.
- **Alerta de estoque crítico:** `verificarEstoqueCritico` destaca produtos esgotados (`0`) e com estoque baixo (`<= 5`).

## Stack Tecnológica

- **Front-end:** HTML5, CSS3, JavaScript (deploy na **Vercel**)
- **Back-end:** Node.js + Express (deploy na **Vercel**, ex.: `skewers-order-backend`)
- **Banco de Dados:** PostgreSQL (**Neon**)
- **Autenticação:** JWT (`jsonwebtoken`) + hash de senha (`bcrypt`)
- **E-mail transacional:** **Resend** (`RESEND_API_KEY`, `RESEND_FROM`)
- **Mensageria:** Integração via link/API do **WhatsApp** (`wa.me`)

## Estrutura Principal (Front-end e Back-end)

- **Front-end (`script.js` e HTML do painel):**
  - `formatarItensPedidoRelatorio(pedido)`
  - `flagAtiva(valor)`
  - `obterComplementosPedido(pedido)`
  - `buscarPedidosDetalhados(inicio, fim)`
  - `montarTextoRelatorio(pedidos, inicio, fim)`
  - `enviarRelatorio(canal)`
  - `enviarFechamentoZap(tipo)`
  - `verificarEstoqueCritico(listaProdutos)`
  - Elementos: `<ul id="listaPedidosDetalhados"></ul>`, `<input type="email" id="emailRelatorio" placeholder="Digite o e-mail" />`
- **Back-end:**
  - `server.js` (rotas, diagnóstico de ambiente e emissão de JWT)
  - `middleware/authAdmin.js` (`exigirAdmin`)

## Endpoints da API (Back-end)

- `POST /admin/login` — autentica `{ usuario, senha }` e retorna `{ mensagem, token }`.
- `GET /api/config-pedido` — retorna configurações públicas da loja (ex.: `whatsappNumber`, `pixKey`, `emailRelatorioPadrao`).
- `GET /api/relatorios/pedidos/:idCliente?inicio=AAAA-MM-DD&fim=AAAA-MM-DD` — lista os pedidos detalhados do período para o tenant informado.
- `POST /api/relatorios/enviar-email` — rota protegida por `exigirAdmin`; recebe `{ tenantId, inicio, fim, emailDestino, textoRelatorio }` e envia o relatório via Resend.

## Variáveis de Ambiente

Configure no `.env` local e em **Settings → Environment Variables** na **Vercel** (marcadas para **Production**):

```env
DATABASE_URL=sua_string_de_conexao_neon_postgresql
ADMIN_USER=seu_usuario_admin
ADMIN_PASS_HASH=$2b$10$hash_bcrypt_da_senha
JWT_SECRET=sua_chave_secreta_jwt
RESEND_API_KEY=sua_chave_api_resend
RESEND_FROM=Relatorios <relatorios@seudominio.com>
WHATSAPP_NUMBER=5581999999999
PIX_KEY=sua_chave_pix
EMAIL_RELATORIO=seu_email_padrao@dominio.com
```

## Como Rodar Localmente

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd <pasta-do-projeto>
   ```
2. Instale as dependências do back-end e inicie o servidor:
   ```bash
   npm install
   npm start
   ```
3. Abra o front-end (ex.: com Live Server no VS Code ou servido localmente) e garanta que `BACKEND_URL` e `ID_CLIENTE` apontem para o ambiente desejado.

## Como Testar e Fazer Deploy

1. Atualize as variáveis na Vercel e execute **Redeploy** em **Deployments**.
2. Nos logs, confira o diagnóstico inicial (`adminUserConfigurado`, `adminPassHashConfigurado`, `jwtSecretConfigurado`).
3. Faça login em `POST /admin/login` para obter o token JWT.
4. Carregue um período com pedidos para popular `#listaPedidosDetalhados`, teste **WhatsApp** e, com `#emailRelatorio` preenchido, teste **Enviar por E-mail** (em caso de `401` do Resend, gere uma nova chave em **API keys**).
