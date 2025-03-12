### 1. **Produto**
   - **Descrição**: Equipamentos eletrônicos em estoque.
   - **Campos**:
     - id (ID do produto) nullable = false
     - nome (Nome do produto, ex: "Smartphone Samsung Galaxy S21") nullable = false
     - categoria_id (ID da categoria, referenciando a tabela de categorias) nullable = false
     - descricao (Descrição detalhada do produto
     - quantidade_em_estoque (Quantidade disponível no estoque) nullable = false
     - fornecedor_id (ID do fornecedor, referenciando a tabela de fornecedores) nullable = false

### 2. **Categoria**
   - **Descrição**: Classificação dos produtos (para facilitar a organização).
   - **Campos**:
     - id (ID da categoria) nullable = false
     - nome (Nome da categoria, ex: "Smartphones", "Notebooks", "Acessórios") nullable = false
     - descricao (Descrição detalhada da categoria)

### 3. **Fornecedor**
   - **Descrição**: Empresas ou pessoas fornecedoras dos produtos.
   - **Campos**:
     - id (ID do fornecedor) nullable = false
     - nome (Nome do fornecedor) nullable = false
     - endereco (Endereço do fornecedor)
     - telefone (Número de telefone)
     - email (E-mail de contato)

### 4. **MovimentacaoEstoque**
   - **Descrição**: Registra as movimentações de entrada (compra) e saída (uso interno) de equipamentos do estoque.
   - **Campos**:
     - id (ID da movimentação) nullable = false
     - produto_id (ID do produto, associando com a tabela de produtos) nullable = false
     - quantidade_movimentada(Quantidade movimentada) nullable = false
     - tipo_de_movimentacao(Tipo de movimentação: "Compra" (entrada) ou "Uso Interno" (saída)) nullable = false
     - data_da_movimentacao (Data da movimentação) nullable = false
     - funcionario_id (ID do funcionário responsável pela movimentação, associando com a tabela de funcionários) nullable = false
     - setor_destino_id (ID do setor de destino, associando com a tabela de setores) 

### 5. **Manutencao**
   - **Descrição**: Controle das manutenções realizadas nos equipamentos.
   - **Campos**:
     - id (ID da manutenção)
     - produto_id (ID do produto)
     - data_inicio (Data de início da manutenção)
     - data_fim (Data de conclusão da manutenção)
     - tipo (Tipo de manutenção: "Preventiva", "Corretiva")
     - descricao (Descrição do serviço realizado)
     - status (Status da manutenção: "Em andamento", "Concluída")
     - funcionario_id (ID do funcionário responsável pela manutenção, associando com a tabela de funcionários)

### 6. **Funcionario**
   - **Descrição**: Funcionários responsáveis pelo controle e movimentação dos produtos.
   - **Campos**:
     - id (ID do funcionário)
     - nome (Nome do funcionário)
     - cargo (Cargo do funcionário, ex: "Gerente", "Estoquista", "Técnico", etc.)
     - email (E-mail de contato)
     - telefone (Telefone de contato)

### 7. **Usuario**
   - **Descrição**: Usuários do sistema, vinculados aos funcionários.
   - **Campos**:
     - id (ID do usuário)
     - funcionario_id (ID do funcionário, associando com a tabela de funcionários)
     - nome_do_usuario (Nome de usuário para login)
     - email (E-mail do usuário)
     - senha (Senha do usuário)

### 8. **Setor**
   - **Descrição**: Setores da empresa para onde os produtos podem ser direcionados.
   - **Campos**:
     - id (ID do setor)
     - nome (Nome do setor, ex: "TI", "Manutenção", "Vendas")

### 9. **Cargo**
   - **Descrição**: Cargos da empresa dos Responsáveis / Funcionários.
   - **Campos**:
     - id (ID do setor)
     - nome (Nome do setor, ex: "TI", "Manutenção", "Vendas")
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

