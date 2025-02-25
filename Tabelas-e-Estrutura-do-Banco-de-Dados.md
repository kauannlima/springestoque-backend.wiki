### 1. **Produto**
   - **Descrição**: Equipamentos eletrônicos em estoque.
   - **Campos**:
     - `id` (ID do produto)
     - `nome` (Nome do produto, ex: "Smartphone Samsung Galaxy S21")
     - `marca` (Marca do produto, ex: "Samsung", "Apple", "LG")
     - `categoria` (Categoria do produto, ex: "Smartphone", "TV", "Câmera", "Computador", etc.)
     - `descricao` (Descrição detalhada do produto)
     - `quantidade_em_estoque` (Quantidade disponível no estoque)
     - `serial_number` (Número de série único para rastreamento)
     - `fornecedor` (Fornecedor ou fabricante)
     - `data_aquisicao` (Data de aquisição ou entrada no estoque)
     - `status` (Estado do produto: "Novo", "Usado", "Recondicionado", "Em Manutenção", "Defeito", etc.)

### 2. **Categoria**
   - **Descrição**: Classificação dos produtos (para facilitar a organização).
   - **Campos**:
     - `id` (ID da categoria)
     - `nome` (Nome da categoria, ex: "Smartphones", "Notebooks", "Acessórios")
     - `descricao` (Descrição detalhada da categoria)

### 3. **Fornecedor**
   - **Descrição**: Empresas ou pessoas fornecedoras dos produtos.
   - **Campos**:
     - `id` (ID do fornecedor)
     - `nome` (Nome do fornecedor)
     - `endereco` (Endereço do fornecedor)
     - `telefone` (Número de telefone)
     - `email` (E-mail de contato)
     - `data_inicio_parceria` (Data de início da parceria com o fornecedor)

### 4. **MovimentacaoEstoque**
   - **Descrição**: Registra as movimentações de entrada e saída de equipamentos do estoque.
   - **Campos**:
     - `id` (ID da movimentação)
     - `produto_id` (ID do produto, associando com a tabela de produtos)
     - `quantidade` (Quantidade movimentada)
     - `tipo` (Tipo de movimentação: "Compra" (entrada) ou "Uso Interno" (saída))
     - `data` (Data da movimentação)
     - `responsavel` (Responsável pela movimentação)
     - `motivo` (Motivo da movimentação: ex: "Compra de fornecedor", "Transferência para o setor X", "Uso interno no setor Y")
     - `setor_destino` (Caso de saída, qual setor recebeu o equipamento, ex: "TI", "Manutenção", "Vendas")

### 5. **Manutencao**
   - **Descrição**: Controle das manutenções realizadas nos equipamentos.
   - **Campos**:
     - `id` (ID da manutenção)
     - `produto_id` (ID do produto)
     - `data_inicio` (Data de início da manutenção)
     - `data_fim` (Data de conclusão da manutenção)
     - `tipo` (Tipo de manutenção: "Preventiva", "Corretiva")
     - `descricao` (Descrição do serviço realizado)
     - `status` (Status da manutenção: "Em andamento", "Concluída")

### 6. **Funcionário**
   - **Descrição**: Funcionários responsáveis pelo controle e movimentação dos produtos.
   - **Campos**:
     - `id` (ID do funcionário)
     - `nome` (Nome do funcionário)
     - `cargo` (Cargo do funcionário, ex: "Gerente", "Estoquista", "Técnico", etc.)
     - `email` (E-mail de contato)
     - `telefone` (Telefone de contato)
     - `data_admissao` (Data de contratação)

## Diagrama do Banco de Dados

Abaixo está o diagrama das tabelas e relacionamentos no banco de dados para o controle de equipamentos eletrônicos.

![Diagrama do Banco de Dados](https://github.com/kauannlima/springestoque-backend/wiki/assets/diagrama.png)
