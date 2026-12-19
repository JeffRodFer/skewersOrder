# Módulo de Relatórios e Pedidos (Multi-Tenant)

Módulo front-end e integração back-end para consulta de pedidos detalhados, normalização de complementos, alertas de estoque crítico e envio de relatórios por **WhatsApp** ou **E-mail**.

## Funcionalidades

- **Consulta de pedidos detalhados por período:** busca pedidos por tenant (`ID_CLIENTE`) e intervalo de datas (`inicio` e `fim`) em `GET /api/relatorios/pedidos/:idCliente`.
- **Formatação resiliente de itens:** `formatarItensPedidoRelatorio` aceita arrays, objetos de quantidades e strings JSON (com fallback para `'Itens não informados'`).
- **Normalização de complementos:** `flagAtiva` + `obterComplementosPedido` evitam falsos positivos (`Boolean('Não')`, `'false'`, etc.) e consolidam `Farofa` e `Vinagrete`.
- **Estado de sessão do relatório:** mantém `ultimosPedidosRelatorio`, `dataInicioRelatorio`, `dataFimRelatorio` e `textoZapCompleto` sincronizados.
- **Envio duplo (WhatsApp e E-mail):** `enviarRelatorio('whatsapp' | 'email')` compartilha via `wa.me` ou envia via `POST /api/relatorios/enviar-email`.
- **Alerta de estoque crítico:** `verificarEstoqueCritico` destaca itens esgotados (`0`) e com estoque baixo (`<= 5`).

## Estrutura principal (Front-end)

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
  - Botões chamando `enviarRelatorio('whatsapp')` e `enviarRelatorio('email')`

## Integração com o Back-end

- `GET /api/config-pedido` — retorna configurações públicas do pedido (ex.: `whatsappNumber`, `pixKey` e, opcionalmente, `emailRelatorioPadrao`).
- `POST /api/relatorios/enviar-email` — recebe `{ tenantId, inicio, fim, emailDestino, textoRelatorio }` e dispara o e-mail no servidor.

### Variáveis de ambiente (Back-end)

- `RESEND_API_KEY` — chave da API para envio de e-mails.
- `WHATSAPP_NUMBER` — número padrão da loja (opcional).
- `PIX_KEY` / `CHAVE_PIX` — chave Pix para checkout (opcional).
- `EMAIL_RELATORIO` — e-mail padrão de relatórios (opcional).

## Como testar

1. Carregue um período no painel para popular `#listaPedidosDetalhados` e o estado do relatório.
2. Clique em **Enviar por WhatsApp** e confira a prévia da mensagem.
3. Preencha `#emailRelatorio`, clique em **Enviar por E-mail** e verifique o retorno da API e os logs do servidor.
