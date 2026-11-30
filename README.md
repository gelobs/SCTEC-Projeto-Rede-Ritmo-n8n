Rede Ritmo — Aula Experimental Grátis

Projeto Avaliativo · SCTEC Aperfeiçoar NoCode e LowCode

Problema

A Rede Ritmo, rede com três academias na Grande Florianópolis, lança mensalmente uma campanha de aula experimental grátis. Os pedidos chegavam de forma descentralizada — anúncios, Instagram e WhatsApp das unidades — e a recepção só conseguia retornar uma parte dos interessados. Pessoas com pressa em começar optavam pela concorrência que respondia mais rápido.

Como a solução funciona

Foi criada uma página única de campanha com formulário que centraliza todos os pedidos. Ao enviar, o formulário dispara um POST para um webhook no n8n, que executa o seguinte fluxo automatizado:

Padronização dos dados — nome sem espaços extras, e-mail em minúsculas, WhatsApp apenas com dígitos
Validação — campo isca anti-robô (honeypot), nome obrigatório, formato de e-mail, dígitos do WhatsApp e detecção de e-mail já cadastrado
Classificação do lead — regra de negócio com três caminhos
Registro no Google Sheets — linha gravada com todos os dados e a temperatura do lead
Notificação no Telegram — aviso imediato para a equipe da unidade
Confirmação na página — o usuário recebe a mensagem de retorno sem sair da página
Regra de negócio

O campo "Quando quer começar?" determina a prioridade de atendimento:

🔥 Quente — quer começar esta semana → recepção liga hoje
🌡️ Morno — quer começar este mês → acompanhar em até três dias
❄️ Frio — ainda pesquisando → nurturing por e-mail

A coluna Temperatura na planilha permite filtrar e ligar primeiro para quem tem mais pressa.

Integração

Google Sheets armazena cada pedido com todos os campos, incluindo a temperatura classificada pelo fluxo. É a fonte de verdade dos leads recebidos.

Telegram notifica a equipe em tempo real com nome, WhatsApp, e-mail, unidade, modalidade, intenção de início e horário do pedido — tudo pronto para o contato imediato.

Como testar

Fluxo completo: acesse a página, preencha todos os campos com dados válidos e clique em "Garantir minha aula gratuita". A confirmação aparece na página, uma linha é gravada no Google Sheets e uma mensagem chega no grupo do Telegram.

Erro de validação: envie o formulário com o nome em branco ou um e-mail sem @. A página exibe a mensagem de erro específica e nenhum dado é gravado.

Pedido duplicado: envie o mesmo e-mail duas vezes. Na segunda tentativa a página informa que o e-mail já está cadastrado.

Campo isca: preencha o campo oculto honeypot via DevTools e envie. O fluxo bloqueia o pedido silenciosamente sem registrar nada.
