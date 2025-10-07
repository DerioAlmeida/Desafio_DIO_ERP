# Desafio_DIO_ERP

1️⃣ Entidades Principais
Cliente

id_cliente (PK)

tipo_cliente (enum: PF, PJ)

nome (PF) / razao_social (PJ)

cpf (PF) / cnpj (PJ) → Validar que apenas um esteja preenchido

telefone

email

endereco

Regra: uma conta pode ser PF ou PJ, mas não ambas. Isso pode ser implementado com uma restrição CHECK no banco.

FormaPagamento

id_pagamento (PK)

tipo_pagamento (ex.: cartão, boleto, PIX, etc.)

descricao

detalhes (ex.: número do cartão, banco, etc.)

Um cliente ou pedido pode ter mais de uma forma de pagamento, então o relacionamento será muitos-para-muitos com Pedido.

Pedido

id_pedido (PK)

id_cliente (FK → Cliente)

data_pedido

valor_total

status_pedido (ex.: Pendente, Pago, Enviado, Cancelado)

observacoes

PedidoFormaPagamento (tabela associativa)

id_pedido (FK → Pedido)

id_pagamento (FK → FormaPagamento)

valor (quantia paga por essa forma)

Permite registrar múltiplas formas de pagamento por pedido.

Entrega

id_entrega (PK)

id_pedido (FK → Pedido)

status_entrega (ex.: Em preparo, Enviado, Entregue, Cancelado)

codigo_rastreio

data_envio

data_entrega_prevista

data_entrega_real

Cada pedido pode ter uma entrega ou várias entregas, dependendo do modelo de negócio. Aqui consideramos uma entrega por pedido, mas pode ser adaptado.

2️⃣ Relacionamentos

Cliente → Pedido: 1:N (um cliente pode ter vários pedidos)

Pedido → FormaPagamento: N:M (pedido pode ter várias formas de pagamento)

Pedido → Entrega: 1:1 (ou 1:N, dependendo do fluxo de entrega)

Cliente PF/PJ: restrição de preenchimento exclusivo para CPF ou CNPJ.

3️⃣ Diagrama Conceitual Simplificado (ER)
Cliente (id_cliente, tipo_cliente, nome/razao_social, cpf/cnpj, telefone, email, endereco)
      |
      | 1:N
      |
Pedido (id_pedido, id_cliente, data_pedido, valor_total, status_pedido)
      |\
      | \  N:M
      |  \
Entrega (id_entrega, id_pedido, status_entrega, codigo_rastreio, datas)
PedidoFormaPagamento (id_pedido, id_pagamento, valor)
      |
      |
FormaPagamento (id_pagamento, tipo_pagamento, descricao, detalhes)
