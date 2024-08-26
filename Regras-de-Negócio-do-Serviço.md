# **Produtos**

### _Cadastro de Produtos_
* Cada produto deve ter um identificador único (ID).
* Cada produto deve ter name, description, supplier, category, status, unitPrice, quantityOnHand, minimalStockLevel, maximumStockLevel, dateCreated(AutoCreated).
* Atributos obrigatórios name, supplier, category, unitPrice, minimalStockLevel, quantityOnHand, maximumStockLevel.
* Atributos opcionais description.
* O nome do produto não pode ser nulo ou vazio ou deve ser informado
* Nome deve ter entre 3 e 100 caracteres
* Valor unitário deve ser maior que zero, não nulo,
* Quantidade em estoque deve ser maior que zero e não nulo.
* A quantidade inicial do produto deve ser um valor não negativo
* Nível mínimo de estoque deve ter seu valor inicial igual a 1, não pode ser zero ou negativo.
* Nível máximo de estoque deve ser maior ou igual ao nível mínimo de estoque.

### _Atualização de Quantidade_
* A quantidade de um produto deve ser atualizada com base em transações de entrada e saída.
* A quantidade não pode ser negativa. Se uma tentativa de atualização resultar em quantidade negativa, deve ser gerada uma exceção.
* As atualizações devem ser registradas com a data e hora para fins de auditoria.

### _Consultas de Produtos_
* Deve ser possível consultar um produto pelo ID.
* Deve ser possível consultar produtos pelo nome.
* A consulta deve retornar informações completas do produto, incluindo ID, nome, quantidade, preço, descrição, categoria e fornecedor.

### _Remoção de Produtos_
Produtos não podem ser removidos se a quantidade em estoque for menor que zero ou no estoque tiver um quantidade a menos que a solicitada. Menssagem informando a quantidade atual é apresentada na exceção.
A remoção de produtos deve registrar a data e hora para fins de auditoria.
Caso o estoque minimo seja atingido na remoção um alerta deve ser apresentado

### _Transações de Entrada e Saída_
* A entrada de produtos deve aumentar a quantidade disponível no estoque.
* A saída de produtos deve diminuir a quantidade disponível no estoque, respeitando a regra de que a quantidade não pode ser negativa.
* Cada transação deve ser registrada com um identificador único, tipo de transação (entrada ou saída), quantidade e data/hora.

### _Validação de Dados_
* Todos os campos obrigatórios devem ser validados no momento da criação e atualização.
* Dados inválidos ou incorretos devem resultar em mensagens de erro claras e específicas.

### _Desempenho e Escalabilidade_
* O serviço deve ser capaz de lidar com um número razoável de requisições simultâneas sem degradação significativa do desempenho.
* Consultas devem ser otimizadas para retornar resultados rapidamente, especialmente quando lidam com grandes volumes de dados.

### _Segurança e Autorização_
* Apenas usuários autorizados devem poder realizar operações de criação, atualização e exclusão de produtos.
* Operações de leitura podem ser acessíveis a todos os usuários autenticados.

### _Auditoria e Logs_
* Todas as operações de criação, atualização, remoção e transações devem ser registradas em logs para auditoria.
* Logs devem incluir detalhes sobre a operação, o usuário que a executou e a data/hora.

### _Integridade de Dados_
* O serviço deve garantir que as operações de entrada e saída mantenham a integridade do estoque, assegurando que a quantidade em estoque reflita com precisão todas as transações realizadas.

# **Categorias**
### _Cadastro de Categorias_
* Cada categoria deve ter um identificador único (ID).
* O nome da categoria deve ser único dentro do sistema.
* A descrição da categoria é opcional, mas se fornecida, deve ser uma String.

### _Atribuição de Categorias aos Produtos_
* Cada produto deve ser associado a uma ou mais categorias.
* A associação entre produtos e categorias deve ser armazenada de forma que permita múltiplas categorias para um único produto.

### _Consultas de Categorias_
* Deve ser possível consultar uma categoria pelo ID.
* Deve ser possível consultar categorias pelo nome.
* A consulta deve retornar informações completas da categoria, incluindo ID, nome e descrição.

### _Atualização de Categorias_
* O nome e a descrição de uma categoria podem ser atualizados.
* Atualizações no nome de uma categoria devem garantir que o novo nome seja único dentro do sistema.

### _Remoção de Categorias_
* Categorias não podem ser removidas se estiverem associadas a produtos. Nesse caso, deve-se remover a associação dos produtos com a categoria antes de permitir a remoção.
* A remoção de categorias deve registrar a data e hora para fins de auditoria.

### _Validação de Dados para Categorias_
* Todos os campos obrigatórios para categorias devem ser validados no momento da criação e atualização (e.g., nome).
* Dados inválidos ou incorretos devem resultar em mensagens de erro claras e específicas.

### _Associar Produtos a Categorias_
* A API deve permitir adicionar, remover e listar as categorias associadas a um produto.
* A associação deve ser atualizada imediatamente após qualquer modificação.

### _Consultar Produtos por Categoria_
* Deve ser possível consultar produtos filtrados por uma ou mais categorias.
* A consulta deve retornar todos os produtos que pertencem à categoria especificada, com informações completas do produto.

### _Integridade de Dados para Categorias_
* O sistema deve garantir que as associações entre produtos e categorias sejam mantidas corretamente e que a integridade dos dados seja preservada durante as operações de atualização e remoção.

### _Segurança e Autorização para Categorias_
* Apenas usuários autorizados devem poder criar, atualizar e remover categorias.
* Acesso para consultar categorias pode ser mais amplo, mas operações de modificação devem ser restritas a usuários autenticados e autorizados.

# **Fornecedores**

### _Cadastro de Fornecedores_
* Cada fornecedor deve ter um identificador único (ID).
* O nome do fornecedor deve ser único dentro do sistema.
* A descrição do fornecedor é opcional, mas se fornecida, deve ser uma String.
* Dados Obrigatórios: Nome, CNPJ (ou equivalente), endereço, informações de contato, condições de pagamento e categorias de produtos fornecidos.

### _Atribuição de Fornecedores as Categorias e Produtos_
* Cada fornecedor deve ser associado a uma lista de uma ou mais categorias.
* A associação entre produtos e categorias deve ser armazenada de forma que permita múltiplas categorias para um único produto.
* Produtos Associados: Cada fornecedor pode ser associado a um ou mais produtos com parâmetros como preço unitário, condições de compra, prazos de entrega e quantidades disponíveis.
* Multifornecedores: Um produto pode ter múltiplos fornecedores, com a opção de definir um fornecedor principal e secundários.

### _Atualização de Fornecedores_
* Atualização e Inativação: Possibilidade de atualizar informações e marcar fornecedores como inativos, sem removê-los do histórico.

### _Condições de Fornecimento_
* Condições de Pagamento: Possibilidade de definir condições de pagamento diferenciadas, como à vista, a prazo, com desconto para antecipação.

### _Gestão de Catálogo e Disponibilidade_
* Atualização de Catálogo: Sistema para que fornecedores atualizem automaticamente informações como disponibilidade de estoque e variações de preço.