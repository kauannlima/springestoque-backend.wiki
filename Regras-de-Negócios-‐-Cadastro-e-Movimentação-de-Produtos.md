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

### Resumo do Fluxo

- **Cadastro de produto** define a quantidade inicial de estoque.
- Movimentações de **ENTRADA** aumentam a quantidade em estoque.
- Movimentações de **SAÍDA** e **MANUTENÇÃO** diminuem a quantidade em estoque:
  - **SAÍDA**: diminui diretamente o estoque (com a restrição de que não pode ser inferior à quantidade disponível no estoque).
  - **MANUTENÇÃO**: diminui o estoque temporariamente, mas as unidades são **reabastecidas** quando a manutenção for concluída.

---

### Exemplo de Fluxo de Movimentação

1. Cadastro de **Produto A** com 50 unidades no estoque.
2. Movimentação de **ENTRADA** de 30 unidades: Estoque do Produto A = 50 + 30 = 80 unidades.
3. Movimentação de **SAÍDA** de 10 unidades: Estoque do Produto A = 80 - 10 = 70 unidades.
4. Tentativa de **SAÍDA** de 80 unidades falha (estoque insuficiente).
5. Movimentação de **MANUTENÇÃO** de 20 unidades: Estoque do Produto A = 70 - 20 = 50 unidades.
6. Após **Conclusão** da manutenção, as 20 unidades retiradas são adicionadas de volta ao estoque: Estoque do Produto A = 50 + 20 = 70 unidades.

---

### Considerações Finais

- As movimentações de **ENTRADA** e **SAÍDA** alteram diretamente a quantidade de estoque.
- As movimentações de **MANUTENÇÃO** alteram o estoque apenas temporariamente e são revertidas quando a manutenção é concluída.
- **SAÍDA** não será permitida se a quantidade do produto no estoque for inferior à quantidade solicitada para retirada.

Essas regras asseguram que o estoque de produtos seja gerenciado de forma precisa e consistente ao longo do tempo.
