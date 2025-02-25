### 1. **Produto**
   - **Descrição**: Equipamentos eletrônicos em estoque.
   - **Campos**:
     - `id` (ID do produto)
     - `nome` (Nome do produto)
     - `marca` (Marca do produto)
     - `categoria` (Categoria do produto)
     - `descricao` (Descrição detalhada do produto)
     - `quantidade_em_estoque` (Quantidade disponível no estoque)
     - `serial_number` (Número de série único para rastreamento)
     - `fornecedor` (Fornecedor ou fabricante)
     - `data_aquisicao` (Data de aquisição)
     - `status` (Estado do produto: "Novo", "Usado", "Em Manutenção", etc.)

### 2. **Categoria**
   - **Descrição**: Classificação dos produtos.
   - **Campos**:
     - `id` (ID da categoria)
     - `nome` (Nome da categoria)
     - `descricao` (Descrição da categoria)

### 3. **Fornecedor**
   - **Descrição**: Fornecedores dos produtos.
   - **Campos**:
     - `id` (ID do fornecedor)
     - `nome` (Nome do fornecedor)
     - `endereco` (Endereço)
     - `telefone` (Telefone)
     - `email` (E-mail)
     - `data_inicio_parceria` (Data de início da parceria)

### 4. **MovimentacaoEstoque**
   - **Descrição**: Registra as movimentações de entrada (compra) e saída (uso interno) de equipamentos.
   - **Campos**:
     - `id` (ID da movimentação)
     - `produto_id` (ID do produto)
     - `quantidade` (Quantidade movimentada)
     - `tipo` (Tipo de movimentação: "Compra" ou "Uso Interno")
     - `data` (Data da movimentação)
     - `responsavel` (Responsável pela movimentação)
     - `motivo` (Motivo da movimentação)
     - `setor_destino` (Setor para o qual o produto foi transferido, caso de saída)

### 5. **Funcionario**
   - **Descrição**: Funcionários da empresa, que podem realizar movimentações no estoque.
   - **Campos**:
     - `id` (ID do funcionário)
     - `nome` (Nome do funcionário)
     - `cargo` (Cargo)
     - `email` (E-mail)
     - `telefone` (Telefone)
     - `data_admissao` (Data de admissão)

### 6. **Usuario**
   - **Descrição**: Usuários do sistema, que são associados aos funcionários.
   - **Campos**:
     - `id` (ID do usuário)
     - `funcionario_id` (ID do funcionário associado)
     - `usuario` (Nome de usuário para login)
     - `senha` (Senha)

### 7. **Manutencao**
   - **Descrição**: Controle das manutenções realizadas nos equipamentos.
   - **Campos**:
     - `id` (ID da manutenção)
     - `produto_id` (ID do produto)
     - `data_inicio` (Data de início da manutenção)
     - `data_fim` (Data de conclusão da manutenção)
     - `tipo` (Tipo de manutenção: "Preventiva", "Corretiva")
     - `descricao` (Descrição do serviço realizado)
     - `status` (Status da manutenção: "Em andamento", "Concluída")

---

### **Funcionalidades Principais**:

- **Movimentações de Estoque**:
   - **Entrada (Compra)**: Registre a compra de novos produtos, associando com um fornecedor.
   - **Saída (Uso Interno)**: Registre a saída dos produtos para **uso interno**, associando ao setor para o qual o produto foi direcionado (por exemplo: TI, Manutenção, etc.).

- **Controle de Funcionários e Usuários**:
   - **Funcionários**: São registrados como membros da empresa.
   - **Usuários**: Cada usuário é associado a um funcionário e tem acesso ao sistema.

- **Histórico de Movimentação**:
   - Cada movimentação (entrada ou saída) é registrada, criando um histórico detalhado de quando e por quem os produtos foram movidos. Isso facilita o rastreamento e o controle de movimentações no estoque.

- **Manutenção de Equipamentos**:
   - Registre e acompanhe as manutenções realizadas em equipamentos, com detalhes sobre tipo, descrição e status de conclusão.