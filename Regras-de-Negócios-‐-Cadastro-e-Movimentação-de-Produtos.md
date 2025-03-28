## Regras de Negócio - Cadastro e Movimentação de Produtos  

### 📌 Cadastro de Produtos  

1. **Cadastro de Produto**:  
   - Nome do produto  
   - Categoria  
   - Descrição  
   - **Quantidade em estoque (sempre inicia com 0)**  
   - Fornecedor  

2. **Valor Atual do Estoque**:  
   - Atualizado conforme movimentações de **entrada, saída e manutenção**.  

---

### 📌 Movimentação de Estoque  

O sistema permite três tipos de movimentação:  

#### ✅ ENTRADA (Compra)  
- **Adiciona** ao estoque.  
- Exemplo: Se o produto tem **50 unidades** e entra **30 unidades**, o estoque passa para **80 unidades**.  

#### ❌ SAÍDA (Uso Interno)  
- **Remove** do estoque.  
- Exemplo: Se o estoque tem **80 unidades** e saem **10 unidades**, o estoque passa para **70 unidades**.  
- **Restrição**: Não pode sair mais do que tem disponível.  

#### 🔧 MANUTENÇÃO  
- Remove temporariamente do estoque.  
- Quando concluída, a quantidade volta ao estoque.  
- Exemplo: Se o estoque tem **100 unidades**, e **20 unidades** entram em manutenção:  
  - Durante a manutenção: Estoque = **80 unidades**  
  - Após conclusão: Estoque volta para **100 unidades**.  

---

### 📌 Exclusão de Movimentação de Estoque  

#### 🔄 **Exclusão de Movimentação de ENTRADA**  
- A quantidade adicionada ao estoque é **subtraída** ao excluir a movimentação.  
- Exemplo:  
  - Estoque inicial: **100 unidades**  
  - Entrada de **20 unidades** → Estoque = **120 unidades**  
  - Exclusão da entrada → Estoque volta para **100 unidades**  

#### ⚠️ **Verificação de Estoque Insuficiente na Exclusão de ENTRADA**  
Se o estoque atual **não for suficiente**, a exclusão é **bloqueada**.  

##### ❌ Exemplo de erro:  
- Estoque atual: **10 unidades**  
- Uma movimentação de **ENTRADA** de **30 unidades** foi registrada → Estoque = **40 unidades**  
- Tentativa de excluir essa entrada: O estoque ficaria **-20 unidades** ❌ (não permitido)  
- O sistema lança a exceção **Estoque Insuficiente** e impede a exclusão.  

---

### 📌 Cancelamento de Movimentação  

- **Se a movimentação for de ENTRADA**, o estoque é **reduzido** pela quantidade movimentada ao excluir.  
- **Se a movimentação for de SAÍDA**, o estoque é **aumentado** pela quantidade movimentada ao excluir.  

---

### 🔄 **Resumo do Fluxo de Movimentação e Exclusão**  

- Produto sempre cadastrado com **0 unidades**.  
- **ENTRADA**: Aumenta o estoque.  
- **SAÍDA**: Diminui o estoque (com restrição de quantidade disponível).  
- **MANUTENÇÃO**: Diminui temporariamente, mas retorna após conclusão.  
- **Exclusão de movimentação**:  
  - **ENTRADA** → Subtrai a quantidade do estoque.  
  - **SAÍDA** → Adiciona a quantidade de volta ao estoque.  
  - **Se a exclusão de ENTRADA causar estoque negativo, a operação é bloqueada.**  

---

### 🛠️ **Exemplo de Fluxo Completo**  

1️⃣ Cadastro de **Produto A** com **100 unidades**.  
2️⃣ Movimentação de **ENTRADA** de **20 unidades** → Estoque = **120 unidades**.  
3️⃣ Exclusão da movimentação de **ENTRADA** → Estoque volta para **100 unidades**.  
4️⃣ Se o estoque **for insuficiente** para excluir a movimentação de **ENTRADA**, o sistema impede a exclusão e lança a exceção **Estoque Insuficiente**.  