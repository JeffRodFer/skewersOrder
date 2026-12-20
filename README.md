# Sistema de Cardápio Digital, Pedidos e Relatórios (Multi-Tenant)

Plataforma web multi-tenant para restaurantes e espetinhos, com cardápio digital, fluxo de pedidos integrado ao **WhatsApp**, controle de estoque crítico e painel de relatórios com envio por **WhatsApp** ou **E-mail**.

## Funcionalidades

### Cliente (Cardápio e Pedido)
- **Cardápio digital responsivo** com escolha de itens e complementos (ex.: Farofa e Vinagrete).
- **Modalidade de pedido (`Entrega` ou `Retira`):**
  - **Entrega:** calcula/aplica a taxa de entrega para o endereço informado.
  - **Retira:** cliente retira na loja com isenção da taxa de entrega.
- **Campo de observações** com limite de **90 caracteres**.
- **Finalização integrada ao WhatsApp** com resumo estruturado do pedido e suporte a chave Pix configurável.

### Painel / Lojista (Relatórios e Gestão)
- **Consulta de pedidos detalhados por período** (`inicio` e `fim`) filtrados por loja (`ID_CLIENTE`).
- **Formatação resiliente de itens:** `formatarItensPedidoRelatorio` aceita arrays, objetos de quantidades e strings JSON (com fallback para `'Itens não informados'`).
- **Normalização de complementos:** `flagAtiva` + `obterComplementosPedido` tratam valores como `true`, `1`, `'sim'`, `'true'`, `'1'` sem falsos positivos.
- **Estado de sessão do relatório:** mantém `ultimosPedidosRelatorio`, `dataInicioRelatorio`, `dataFimRelatorio` e `textoZapCompleto` sincronizados.
- **Envio duplo de relatórios:** `enviarRelatorio('whatsapp' | 'email')` compartilha via `wa.me` ou dispara por e-mail via `POST /api/relatorios/enviar-email`.
- **Alerta de estoque crítico:** `verificarEstoqueCritico` destaca produtos esgotados (`0`) e com estoque baixo (`<= 5`).

## Stack Tecnológica

- **Front-end:** HTML5, CSS3, JavaScript (deploy na **Vercel**)
- **Back-end:** Node.js + Express (deploy no **Render**)
- **Banco de Dados:** PostgreSQL (**Neon**)
- **E-mail transacional:** **Resend** (`RESEND_API_KEY`)
- **Mensageria:** Integração via link/API do **WhatsApp** (`wa.me`)

## Estrutura Principal (Front-end)

- `script.js`
  - `formatarItensPedidoRelatorio(pedido)`
  - `flagAtiva(valor)`
  - `obterComplementosPedido(pedido)`
  - `buscarPedidosDetalhados(inicio, fim)`
  - `montarTextoRelatorio(pedidos, inicio, fim)`
  - `enviarRelatorio(canal)`
  - `enviarFechamentoZap(tipo)`
  - `verificarEstoqueCritico(listaProdutos)`
- HTML do painel de relatórios
  - `<ul id="listaPedidosDetalhados"></ul>`
  - `<input type="email" id="emailRelatorio" placeholder="Digite o e-mail" />`
  - Botões acionando `enviarRelatorio('whatsapp')` e `enviarRelatorio('email')`

## Endpoints da API (Back-end)

- `GET /api/config-pedido` — retorna configurações públicas da loja (ex.: `whatsappNumber`, `pixKey`, `emailRelatorioPadrao`).
- `GET /api/relatorios/pedidos/:idCliente?inicio=AAAA-MM-DD&fim=AAAA-MM-DD` — lista os pedidos detalhados do período para o tenant informado.
- `POST /api/relatorios/enviar-email` — recebe `{ tenantId, inicio, fim, emailDestino, textoRelatorio }` e envia o relatório via Resend.

## Variáveis de Ambiente

Configure no servidor (`.env` local ou painel do Render):

```env
DATABASE_URL=sua_string_de_conexao_neon_postgresql
RESEND_API_KEY=sua_chave_api_resend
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

## Como Testar o Envio de Relatórios

1. Acesse o painel de relatórios e carregue um período com pedidos para popular `#listaPedidosDetalhados`.
2. Clique em **Enviar por WhatsApp** para conferir a formatação da mensagem.
3. Preencha o campo `#emailRelatorio`, clique em **Enviar por E-mail** e verifique a confirmação na tela e os logs do servidor.
