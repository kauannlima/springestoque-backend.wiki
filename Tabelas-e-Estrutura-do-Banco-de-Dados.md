### 1. **Produto**
   - **Descrição**: Equipamentos eletrônicos em estoque.
   - **Campos**:
     - `id` (ID do produto)
     - `nome` (Nome do produto, ex: "Smartphone Samsung Galaxy S21")
     - `marca` (Marca do produto, ex: "Samsung", "Apple", "LG")
     - `categoria_id` (ID da categoria, referenciando a tabela de categorias)
     - `descricao` (Descrição detalhada do produto)
     - `quantidade_em_estoque` (Quantidade disponível no estoque)
     - `serial_number` (Número de série único para rastreamento)
     - `fornecedor_id` (ID do fornecedor, referenciando a tabela de fornecedores)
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

### 4. **MovimentacaoEstoque**
   - **Descrição**: Registra as movimentações de entrada (compra) e saída (uso interno) de equipamentos do estoque.
   - **Campos**:
     - `id` (ID da movimentação)
     - `produto_id` (ID do produto, associando com a tabela de produtos)
     - `quantidade` (Quantidade movimentada)
     - `tipo` (Tipo de movimentação: "Compra" (entrada) ou "Uso Interno" (saída))
     - `data` (Data da movimentação)
     - `responsavel_id` (ID do funcionário responsável pela movimentação, associando com a tabela de funcionários)
     - `setor_destino_id` (ID do setor de destino, associando com a tabela de setores)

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
     - `responsavel_id` (ID do funcionário responsável pela manutenção, associando com a tabela de funcionários)

### 6. **Funcionario**
   - **Descrição**: Funcionários responsáveis pelo controle e movimentação dos produtos.
   - **Campos**:
     - `id` (ID do funcionário)
     - `nome` (Nome do funcionário)
     - `cargo` (Cargo do funcionário, ex: "Gerente", "Estoquista", "Técnico", etc.)
     - `email` (E-mail de contato)
     - `telefone` (Telefone de contato)
     - `data_admissao` (Data de contratação)

### 7. **Usuario**
   - **Descrição**: Usuários do sistema, vinculados aos funcionários.
   - **Campos**:
     - `id` (ID do usuário)
     - `funcionario_id` (ID do funcionário, associando com a tabela de funcionários)
     - `usuario` (Nome de usuário para login)
     - `senha` (Senha do usuário)

### 8. **Setor**
   - **Descrição**: Setores da empresa para onde os produtos podem ser direcionados.
   - **Campos**:
     - `id` (ID do setor)
     - `nome` (Nome do setor, ex: "TI", "Manutenção", "Vendas")

---

### Funcionalidades para o Controle Interno de Equipamentos Eletrônicos:

- **Movimentações de Estoque**:
   - Registre a **compra** de novos produtos, associando ao fornecedor.
   - Registre a **saída** de produtos para **uso interno**, associando o produto ao **setor destino** (ex: "TI", "Manutenção", etc.).
   
- **Manutenção de Equipamentos**:
   - Registre e acompanhe as manutenções realizadas em equipamentos, com detalhes do técnico responsável e status da manutenção.

- **Gestão de Funcionários e Usuários**:
   - Controle de quem é responsável pela movimentação, manutenção e utilização dos produtos.
   - Todos os usuários são vinculados a um funcionário, mas nem todo funcionário precisa ser um usuário do sistema.

## Diagrama do Banco de Dados

Abaixo está o diagrama das tabelas e relacionamentos no banco de dados para o controle de equipamentos eletrônicos.

![Diagrama do Banco de Dados](https://raw.githubusercontent.com/kauannlima/springestoque-backend/main/wiki/assets/diagrama.png)

