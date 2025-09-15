# TG1 – Cenário de negócio, concepção do sistema e modelo de caso de uso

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
- Gerenciar (cadastrar,editar,excluir) usuários  
- Gerenciar (cadastrar,editar,excluir) produtos  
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

- **Cadastrar Produto**: O Administrador solicita ao sistema o cadastro de um novo produto, informando seus dados; o sistema valida e registra o produto.
- **Gerenciar Usuários**: O Administrador solicita ao sistema o cadastro, edição ou exclusão de usuários; o sistema executa a operação conforme permissões.
- **Gerar Relatório Gerencial**: O Administrador solicita ao sistema relatórios consolidados; o sistema processa e apresenta as informações.
- **Cadastrar Cliente**: O Vendedor solicita ao sistema o registro de um novo cliente, informando os dados; o sistema valida e armazena.
- **Registrar Venda**: O Vendedor seleciona cliente e produtos; o sistema calcula o valor total, registra a venda e atualiza o estoque.
- **Consultar Estoque**: O Vendedor solicita ao sistema a consulta do estoque; o sistema apresenta os dados.
- **Atualizar Estoque**: O Estoquista solicita ao sistema atualização de entrada ou saída de produtos; o sistema ajusta as quantidades.
- **Gerar Relatório de Inventário**: O Estoquista solicita ao sistema relatórios de inventário; o sistema processa e exibe.
- **Consultar Histórico de Compras**: O Cliente acessa seu login e solicita ao sistema o histórico; o sistema apresenta a lista de compras.

---

### 2.3 Caso de uso crítico (detalhado): Registrar Venda

**Nome**: Registrar Venda
**Código**: UC-05
**Ator Primário**: Vendedor
**Atores Secundários**: Cliente, Sistema de Estoque
**Pré-condição**: O cliente deve estar cadastrado no sistema e o produto disponível em estoque.
**Pós-condição**: Venda registrada, estoque atualizado, comprovante gerado.
**Pontos de inclusão**: “Cadastrar Cliente” (quando cliente ainda não existir).
**Pontos de extensão**: “Emitir Relatório de Vendas” (opcional após a venda).

**Fluxo Principal**:
- O Vendedor acessa o módulo de vendas.
- O Vendedor seleciona o cliente ou aciona o caso de uso “Cadastrar Cliente”.
- O Vendedor escolhe os produtos e respectivas quantidades.
- O Sistema calcula automaticamente o valor total da venda.
- O Vendedor confirma a venda.
- O Sistema atualiza o estoque.
- O Sistema gera o comprovante da venda.

**Fluxo Alternativo:**  
- 3a. Se o produto não estiver disponível em quantidade suficiente, o sistema notifica o vendedor e sugere ajuste.  

**Pós-condição:**  
- Venda registrada, estoque atualizado, cliente vinculado à compra.  

---

### 2.4 Diagrama de Caso de Uso (UML)

<img width="412" height="663" alt="image" src="https://github.com/user-attachments/assets/fcf31d16-8d35-4add-9aca-b46f3a6e7801" />

<img width="353" height="327" alt="image" src="https://github.com/user-attachments/assets/cca6e67a-d445-463b-bd71-ca8b1ff7905c" />


