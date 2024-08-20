# Produtos
### Cadastro 
* A quantidade inicial do produto deve ser um valor não negativo
* O preço do produto deve ser um double e não poder ser zero nem negativo
* Nível mínimo de estoque deve ter seu valor inicial igual a 1, não pode ser zero ou negativo.
* Nível máximo de estoque deve ser maior ou igual ao nível mínimo de estoque.
* O produto pode ter uma descrição opcional.

### Atualização de Quantidade:
* A quantidade de um produto deve ser atualizada com base em transações de entrada e saída.
* A quantidade não pode ser negativa. Se uma tentativa de atualização resultar em quantidade negativa, deve ser gerada uma exceção.
* As atualizações devem ser registradas com a data e hora para fins de auditoria.

### Consultas de Produtos
* Deve ser possível consultar um produto pelo ID.
* Deve ser possível consultar produtos pelo nome.
* A consulta deve retornar informações completas do produto, incluindo ID, nome, quantidade, preço, descrição, categoria e fornecedor.

### Remoção de Produtos

### Transações de Entrada e Saída
### Validação de Dados
* Todos os campos obrigatórios devem ser validados no momento da criação e atualização.
* Dados inválidos ou incorretos devem resultar em mensagens de erro claras e específicas.
### Desempenho e Escalabilidade
### Segurança e Autorização
### Auditoria e Logs
### Integridade de Dados


# Categorias

