## Regras de Negócios - Cadastro e Movimentação de Produtos

### Cadastro de Produtos

1. **Cadastro de Produto**: Ao cadastrar um produto, as seguintes informações são registradas:
    - **Nome do produto**
    - **Categoria**
    - **Descrição**
    - **Quantidade em estoque** (no cadastro foi alterado para sempre ser cadastrado com 0 quantidades)
    - **Fornecedor**

2. **Valor Atual do Estoque**: O valor de **quantidade em estoque** é atualizado conforme as movimentações realizadas, como **entradas** e **saídas**.

---

### Movimentação de Estoque

O sistema permite registrar três tipos principais de movimentação que afetam a quantidade em estoque de um produto:

1. **ENTRADA** ("Compra - Entrada"):
    - **Descrição**: Quando uma movimentação do tipo **ENTRADA** é realizada, ela **adiciona** ao estoque do produto.
    - **Processo**: A quantidade informada na movimentação é **somada** à quantidade atual de estoque do produto.
    - **Exemplo**: Se o estoque do produto "Produto A" estava com 50 unidades e uma movimentação de **ENTRADA** de 30 unidades é registrada, o estoque do "Produto A" será atualizado para 80 unidades.

2. **SAÍDA** ("Uso Interno - Saída"):
    - **Descrição**: Quando uma movimentação do tipo **SAÍDA** ocorre, a quantidade informada é **subtraída** do estoque do produto.
    - **Processo**: A quantidade informada na movimentação será **subtraída** da quantidade atual de estoque.
    - **Exemplo**: Se o estoque do produto "Produto A" estava com 80 unidades e uma movimentação de **SAÍDA** de 10 unidades é registrada, o estoque do "Produto A" será atualizado para 70 unidades.
    - **Restrição**: Não será possível registrar uma **SAÍDA** se a quantidade em estoque do produto for inferior à quantidade que se deseja retirar.

3. **MANUTENÇÃO** ("Manutenção"):
    - **Descrição**: Quando uma movimentação do tipo **MANUTENÇÃO** ocorre, a quantidade informada é **subtraída** do estoque do produto durante o processo de manutenção.
    - **Processo**: A quantidade de unidades é **subtraída** do estoque enquanto o produto está em manutenção.
    - **Atualização após Conclusão**: Quando o status da manutenção é alterado para **"Concluído"**, a quantidade do produto que foi retirada durante a manutenção é **adicionada** de volta ao estoque.
    - **Exemplo**:
        - Inicialmente, o produto "Produto A" tem 100 unidades em estoque.
        - Durante a manutenção, 20 unidades são retiradas do estoque. O estoque do "Produto A" agora é 80 unidades.
        - Após a conclusão da manutenção, as 20 unidades retiradas são adicionadas de volta ao estoque, atualizando o estoque para 100 unidades novamente.

---

### Exclusão de Movimentação de Estoque

Quando uma movimentação de **ENTRADA** é registrada e posteriormente excluída, o estoque deve ser atualizado de forma adequada:

1. **Exclusão de Movimentação de ENTRADA**:
    - **Processo**: Ao excluir uma movimentação de **ENTRADA**, a quantidade adicionada ao estoque é **subtraída** do estoque atual.
    - **Exemplo**: Se o estoque inicial de um produto é **100 unidades** e uma movimentação de **ENTRADA** de **20 unidades** foi registrada (estoque atualizado para **120 unidades**), ao excluir a movimentação de **ENTRADA**, o estoque volta a **100 unidades**.
    
2. **Verificação de Estoque Insuficiente para Exclusão de ENTRADA**:
    - Antes de excluir uma movimentação de **ENTRADA**, o sistema verifica se o estoque do produto é **suficiente** para realizar a exclusão.
    - **Exemplo de erro de estoque insuficiente**:
        - Se o estoque atual do produto é **10 unidades** e uma movimentação de **ENTRADA** de **30 unidades** foi registrada (atualizando o estoque para **40 unidades**), tentar excluir a movimentação de **ENTRADA** de **30 unidades** não será possível, pois o estoque seria reduzido para **-20 unidades**, o que não é permitido.
        - **Exceção**: Se o estoque não for suficiente para realizar a exclusão da movimentação de **ENTRADA**, o sistema lança a exceção **Estoque Insuficiente**, impedindo a exclusão.

3. **Cancelamento de Movimentação**:
    - **Se a movimentação for de ENTRADA**, o estoque é **reduzido** pela quantidade movimentada ao excluir a movimentação.
    - **Se a movimentação for de SAÍDA**, o estoque é **aumentado** pela quantidade movimentada ao excluir a movimentação.

---

### Resumo do Fluxo de Movimentação e Exclusão

- **Cadastro de produto** define a quantidade inicial de estoque (sempre com 0 unidades).
- Movimentações de **ENTRADA** aumentam a quantidade em estoque.
- Movimentações de **SAÍDA** e **MANUTENÇÃO** diminuem a quantidade em estoque:
  - **SAÍDA**: diminui diretamente o estoque (com a restrição de que não pode ser inferior à quantidade disponível no estoque).
  - **MANUTENÇÃO**: diminui o estoque temporariamente, mas as unidades são **reabastecidas** quando a manutenção for concluída.
- Exclusão de movimentação:
  - **ENTRADA**: ao excluir, a quantidade adicionada ao estoque é **subtraída** do estoque.
  - **SAÍDA**: ao excluir, a quantidade retirada do estoque é **adicionada** de volta ao estoque.
  - A exclusão de **ENTRADA** é impedida se o estoque não for suficiente para reverter a movimentação, resultando em uma exceção **Estoque Insuficiente**.

---

### Exemplo de Fluxo de Movimentação e Exclusão

1. Cadastro de **Produto A** com **100 unidades** no estoque.
2. Movimentação de **ENTRADA** de **20 unidades**: Estoque do Produto A = 100 + 20 = **120 unidades**.
3. Tentativa de **excluir a movimentação de ENTRADA** de 20 unidades: Estoque do Produto A = 120 - 20 = **100 unidades**.
4. Se o estoque fosse **insuficiente** para excluir a movimentação de ENTRADA (ex: estoque atual de 10 unidades e movimentação de 30 unidades), a exclusão falharia e uma exceção de **Estoque Insuficiente** seria gerada.
