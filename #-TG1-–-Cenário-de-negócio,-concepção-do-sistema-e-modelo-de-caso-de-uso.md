### André Lima - 10410280
### Giovanni Suppo - 10438719
### Henrique Durão - 10438068
---

## 1. Cenário de negócio / Concepção

### 1.1 Problema ou oportunidade percebida
Muitas pequenas e médias empresas têm dificuldade em gerenciar suas vendas, estoque e relacionamento com clientes de forma integrada. Atualmente, o controle é feito em planilhas ou sistemas fragmentados, gerando erros, retrabalho e perda de informações importantes para a tomada de decisão.

### 1.2 Razão ou justificativa para a demanda
Um sistema centralizado permitirá que o negócio tenha:
- Melhor controle de vendas e estoque em tempo real;  
- Redução de falhas humanas no registro de informações;  
- Relatórios analíticos para apoiar decisões estratégicas;  
- Maior satisfação do cliente devido à agilidade no atendimento.  

### 1.3 Descrição sucinta do produto de software
Será desenvolvido um **Sistema Web de Gestão Comercial** que integrará módulos de **cadastro de produtos, controle de estoque, registro de vendas, relatórios e cadastro de clientes**. O sistema será acessível via navegador e adaptado para desktop e dispositivos móveis.  

### 1.4 Clientes, usuários e envolvidos
- **Clientes**: Pequenas e médias empresas do comércio varejista.  
- **Usuários finais**: Vendedores, atendentes, gestores de estoque e administradores do negócio.  
- **Envolvidos indiretos**: Contadores (que utilizam relatórios), clientes finais das empresas (que se beneficiam de melhor atendimento).  

### 1.5 Critérios de qualidade do produto
- **Usabilidade**: interface simples e intuitiva.  
- **Confiabilidade**: sistema estável, com backup e recuperação de dados.  
- **Desempenho**: respostas rápidas mesmo em múltiplos acessos simultâneos.  
- **Segurança**: autenticação de usuários, criptografia de dados sensíveis.  
- **Portabilidade**: acesso em diferentes navegadores e dispositivos móveis.  

---

## 2. Modelo de Caso de Uso

### 2.1 Identificação dos casos de uso por ator

**Ator: Administrador**  
- Cadastrar/editar/excluir usuários  
- Cadastrar/editar/excluir produtos  
- Gerar relatórios gerenciais  

**Ator: Vendedor**  
- Registrar venda  
- Consultar estoque  
- Cadastrar cliente  

**Ator: Cliente**  
- Consultar histórico de compras (via login próprio)  

**Ator: Estoquista**  
- Atualizar estoque  
- Gerar relatórios de inventário  

---

### 2.2 Descrição resumida dos casos de uso

- **Cadastrar Produto**: Administrador insere dados de novos produtos no sistema.  
- **Registrar Venda**: Vendedor seleciona cliente, produtos e confirma a venda.  
- **Atualizar Estoque**: Estoquista dá entrada em novos produtos ou baixa estoque.  
- **Gerar Relatório**: Administrador ou estoquista emite relatórios de vendas e estoque.  
- **Cadastrar Cliente**: Vendedor registra novos clientes no sistema.  
- **Consultar Histórico de Compras**: Cliente acessa suas compras realizadas.  

---

### 2.3 Caso de uso crítico (detalhado): Registrar Venda

**Nome:** Registrar Venda  
**Ator Primário:** Vendedor  
**Atores Secundários:** Cliente, Sistema de Estoque  
**Descrição:** Este caso de uso descreve o processo pelo qual o vendedor realiza a venda de produtos para um cliente, garantindo atualização automática do estoque.  

**Fluxo Principal (sucesso):**  
1. O vendedor acessa o módulo de vendas.  
2. O vendedor seleciona ou cadastra o cliente.  
3. O vendedor escolhe os produtos e quantidades desejadas.  
4. O sistema calcula o valor total da venda.  
5. O vendedor confirma a venda.  
6. O sistema atualiza o estoque automaticamente.  
7. O sistema gera o comprovante da venda.  

**Fluxo Alternativo:**  
- 3a. Se o produto não estiver disponível em quantidade suficiente, o sistema notifica o vendedor e sugere ajuste.  

**Pós-condição:**  
- Venda registrada, estoque atualizado, cliente vinculado à compra.  

---

### 2.4 Diagrama de Caso de Uso (UML)

<img width="412" height="663" alt="image" src="https://github.com/user-attachments/assets/fcf31d16-8d35-4add-9aca-b46f3a6e7801" />

<img width="353" height="327" alt="image" src="https://github.com/user-attachments/assets/cca6e67a-d445-463b-bd71-ca8b1ff7905c" />


