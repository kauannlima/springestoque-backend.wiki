### 1. **Produto**
A tabela **Produto** armazena os dados dos equipamentos eletrônicos no estoque.

- **Campos**:
  - `id`: ID do produto.
  - `nome`: Nome do produto.
  - `marca`: Marca do produto.
  - `categoria`: Categoria do produto.
  - `descricao`: Descrição detalhada do produto.
  - `quantidade_em_estoque`: Quantidade disponível no estoque.
  - `serial_number`: Número de série único.
  - `fornecedor`: Fornecedor ou fabricante.
  - `data_aquisicao`: Data de aquisição.
  - `status`: Estado do produto (ex: "Novo", "Em Manutenção").

### 2. **Categoria**
A tabela **Categoria** organiza os produtos em grupos para facilitar a busca e controle.

- **Campos**:
  - `id`: ID da categoria.
  - `nome`: Nome da categoria.
  - `descricao`: Descrição da categoria.

### 3. **Fornecedor**
A tabela **Fornecedor** registra as empresas ou pessoas que fornecem os produtos.

- **Campos**:
  - `id`: ID do fornecedor.
  - `nome`: Nome do fornecedor.
  - `endereco`: Endereço do fornecedor.
  - `telefone`: Número de telefone.
  - `email`: E-mail de contato.
  - `data_inicio_parceria`: Data de início da parceria.

### 4. **MovimentacaoEstoque**
A tabela **MovimentacaoEstoque** registra as movimentações de entrada e saída de produtos do estoque.

- **Campos**:
  - `id`: ID da movimentação.
  - `produto_id`: ID do produto (relacionado com a tabela Produto).
  - `quantidade`: Quantidade movimentada.
  - `tipo`: Tipo de movimentação ("Compra" ou "Uso Interno").
  - `data`: Data da movimentação.
  - `responsavel`: Responsável pela movimentação.
  - `motivo`: Motivo da movimentação (ex: "Compra de fornecedor", "Uso interno no setor X").
  - `setor_destino`: Setor que recebeu o produto (para saídas).

### 5. **Manutencao**
A tabela **Manutencao** controla as manutenções realizadas nos produtos.

- **Campos**:
  - `id`: ID da manutenção.
  - `produto_id`: ID do produto (relacionado com a tabela Produto).
  - `data_inicio`: Data de início da manutenção.
  - `data_fim`: Data de conclusão.
  - `tipo`: Tipo de manutenção ("Preventiva" ou "Corretiva").
  - `descricao`: Descrição do serviço realizado.
  - `status`: Status da manutenção ("Em andamento" ou "Concluída").
  - `tecnico_responsavel`: Técnico responsável pela manutenção.

### 6. **Funcionário**
A tabela **Funcionário** mantém o registro dos funcionários da empresa que lidam com os produtos, mas **nem todos os funcionários** serão usuários do sistema.

- **Campos**:
  - `id`: ID do funcionário.
  - `nome`: Nome do funcionário.
  - `cargo`: Cargo do funcionário.
  - `email`: E-mail de contato.
  - `telefone`: Número de telefone.
  - `data_admissao`: Data de contratação.

### 7. **Usuário**
A tabela **Usuário** é para controlar os **usuários do sistema**, que podem ser tanto funcionários quanto outros usuários da empresa com acesso ao sistema. Nem todos os **funcionários** precisarão ser usuários.

- **Campos**:
  - `id`: ID do usuário.
  - `nome`: Nome do usuário.
  - `email`: E-mail de contato.
  - `senha`: Senha para acessar o sistema.
  - `cargo`: Cargo do usuário (associado ao cargo do funcionário).
  - `funcionario_id`: ID do funcionário (caso o usuário seja um funcionário).
  - `data_criacao`: Data de criação do usuário.
  - `status`: Status do usuário (ativo ou inativo).

### 8. **Equipamento com Defeito**
A tabela **Equipamento com Defeito** controla os produtos que estão com defeito ou fora de operação.

- **Campos**:
  - `id`: ID do equipamento com defeito.
  - `produto_id`: ID do produto.
  - `data_identificacao_defeito`: Data de identificação do defeito.
  - `descricao_defeito`: Descrição do defeito.
  - `status_defeito`: Status do defeito ("Em análise", "Em manutenção", etc.).
  - `data_conclusao`: Data de conclusão.

---

## Funcionalidades

### Movimentações de Estoque
- **Compra de Produtos**: Registre a entrada de novos produtos, associando-os ao fornecedor.
- **Uso Interno**: Registre a saída de produtos para uso interno, associando-os ao setor de destino (ex: TI, Manutenção).

### Manutenção de Equipamentos
- Registre e acompanhe as manutenções realizadas nos produtos, com informações detalhadas sobre o técnico responsável e o status da manutenção.

### Controle de Equipamentos com Defeito
- Acompanhe o status dos produtos com defeito, registrando manutenções realizadas ou a necessidade de substituição.

### Gestão de Funcionários e Usuários
- **Funcionários**: Registre os dados dos funcionários, mas nem todos precisam ter acesso ao sistema.
- **Usuários**: Controle de usuários que têm acesso ao sistema, incluindo **funcionários** e outras pessoas autorizadas, como gestores ou supervisores.

---

Essa estrutura agora reflete um controle mais eficiente de **usuários** (aqueles com acesso ao sistema) e **funcionários** (aqueles que trabalham na empresa, mas nem todos têm acesso ao sistema). Além disso, removi o modelo de **Relatório de Estoque** conforme solicitado.

Se precisar de mais algum ajuste, só me avisar!