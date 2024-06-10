# Inventory Management Service

O serviço com foco no gerenciemnto do estoque de todas as peças, ferramentas e materiais essenciais para a operação da empresa. Implementado como um microsserviço, ele controla o cadastro, entradas, saídas e movimentações internas dos itens, possibilitando que os itens necessários estejam sempre disponíveis. Com funcionalidades como reabastecimento automático e reserva de itens para serviços agendados, o serviço de estoque foca em otimizar a gestão e a eficiência da empresa.

***

## Endpoints and Rules

### Gestão de Itens e Peças

#### Cadastro de Itens
* Endpoint: **`POST /items`** 
* Regras:
  * Cada item deve possuir um código único (SKU), nome, descrição, fornecedor, categoria, preço de custo, preço de venda, quantidade em estoque, e local de armazenamento.
  * Validação para evitar duplicação de código único.

#### Atualização de Itens
* Endpoint: **`PUT /items/{item_id}`**
* Regras:
  * Apenas usuários com permissão administrativa podem atualizar itens.
  * Verificação de existência do item antes da atualização.

#### Exclusão de Itens
* Endpoint: **`DELETE /items/{item_id}`**
* Regras:
  * Itens só podem ser excluídos se não houver movimentações pendentes ou registros de movimentação.
  * Verificação de permissões antes da exclusão.


### Controle de Estoque

#### Entrada de Estoque
* Endpoint: **`POST /inventory/in`**
* Regras:
  * Registro deve incluir data de entrada, quantidade, preço de compra, e fornecedor.
  * Atualização automática do saldo de estoque.

#### Saída de Estoque
* Endpoint: **`POST /inventory/out`**
* Regras:
  * Registro deve incluir data de saída, quantidade, preço de venda, e o serviço associado.
  * Redução automática do saldo de estoque.

#### Movimentação Interna
* Endpoint: **`POST /inventory/transfer`**
* Regras:
  * Registro de transferência entre locais de armazenamento deve incluir data, origem, e destino.
  * Atualização dos saldos nos locais de origem e destino.

#### Ajuste de Estoque
* Endpoint: **`POST /inventory/adjust`**
* Regras:
  * Ajustes manuais devem incluir motivo, data, e quantidade ajustada.
  * Registro detalhado para auditoria.


### Níveis de Estoque

#### Consulta de Níveis de Estoque
* Endpoint: **`GET /inventory/levels`**
* Regras:
  * Retornar níveis atuais, mínimos e máximos de cada item.
  * Suporte para filtros por categoria e localização.

#### Reabastecimento Automático
* Endpoint: **`POST /inventory/replenish`**
* Regras:
  * Geração de pedidos de reabastecimento ao atingir o nível mínimo.
  * Notificações para usuários autorizados.


### Integração com Serviços de Vendas e Manutenção

#### Reserva de Peças
* Endpoint: **`POST /inventory/reserve`**
* Regras:
  * Reservar peças para serviços agendados.
  * Atualização do saldo de estoque reservado.

#### Baixa Automática
* Endpoint: **`POST /inventory/consume`**
* Regras:
  * Baixa automática do estoque ao concluir um serviço.
  * Atualização do saldo disponível.

#### Devolução
* Endpoint: **`POST /inventory/return`**
* Regras:
  * Processo de devolução de peças não utilizadas.
  * Ajuste no saldo de estoque e registro de devolução.

5. Relatórios e Auditorias
Relatórios de Estoque

Endpoint: GET /reports/inventory
Regras:
Geração de relatórios de inventário, entradas, saídas, e ajustes.
Suporte para exportação em formatos como CSV e PDF.
Auditoria de Movimentações

Endpoint: GET /audits/inventory
Regras:
Registro detalhado de todas as movimentações de estoque.
Filtros por data, tipo de movimentação, e usuário.
6. Permissões e Segurança
Controle de Acesso

Endpoint: POST /users/permissions
Regras:
Definição de permissões de acordo com o papel do usuário (administrador, operador de estoque, técnico, etc.).
Verificação de permissões em cada operação.
Log de Ações

Endpoint: GET /logs/actions
Regras:
Registro de todas as ações realizadas na API.
Detalhamento do usuário, ação, e timestamp.
7. Integração com Fornecedores
Pedidos de Compra

Endpoint: POST /orders
Regras:
Geração e envio automático de pedidos de compra para fornecedores.
Notificações e acompanhamento do status do pedido.
Recebimento de Mercadorias

Endpoint: POST /orders/receive
Regras:
Registro de recebimento de mercadorias.
Verificação de quantidade e qualidade.
8. Gestão de Devoluções e Garantias
Devolução de Peças Defeituosas

Endpoint: POST /returns/defective
Regras:
Registro e controle de peças devolvidas ao fornecedor por defeito ou garantia.
Ajuste no saldo de estoque e registro da devolução.
Troca de Peças

Endpoint: POST /returns/exchange
Regras:
Processo para troca de peças defeituosas ou erradas.
Ajuste no saldo de estoque.
9. Histórico de Movimentações
Registro Detalhado
Endpoint: GET /inventory/history/{item_id}
Regras:
Manutenção de um histórico detalhado de todas as movimentações de estoque por item.
Ferramenta de busca para consulta rápida.

## How to test

## UML Diagram Link