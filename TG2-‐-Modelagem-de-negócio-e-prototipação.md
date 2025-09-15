# TG2 - Modelagem de negócio e prototipação

## 1. Modelo de Domínio

### 1.1 Modelagem de domínio para o projeto
<img width="425" height="576" alt="image" src="https://github.com/user-attachments/assets/411ec332-8b7a-44f1-9c1b-072f7b37d8b4" />

### 1.2  Como a modelagem foi realizada
A modelagem de domínio foi realizada a partir do cenário de negócio, da concepção do sistema e do modelo de caso de uso definidos no TG1. O objetivo foi identificar e estruturar as principais entidades do sistema de gestão comercial, bem como os relacionamentos entre elas. Foram consideradas as classes essenciais: Cliente, Produto, Venda, ItemVenda e Pagamento, que representam o núcleo funcional do sistema. 

### 1.3 Formas de Modelagem Utilizadas
Na realização da modelagem, foi utilizada a abordagem de diagrama de domínio em UML, estruturada em formato vertical para manter a clareza entre entidades e relacionamentos. Além disso, foram feitas referências a partir da descrição textual dos casos de uso, que serviram como base para validar a existência das entidades e seus atributos principais. A modelagem também poderia ser representada em formato de tabela ou descrições textuais, mas a escolha pelo diagrama visual em UML foi feita pela melhor comunicação dos relacionamentos. 

### 1.4 Processo de Construção da Modelagem
A modelagem foi realizada combinando informações dos padrões de análise e dos casos de uso identificados. As classes **Cliente, Produto e Venda** foram definidas diretamente a partir dos casos de uso “Cadastrar Cliente”, “Cadastrar Produto” e “Registrar Venda”. A classe **ItemVenda** foi introduzida como uma modificação necessária para refletir a relação entre “Venda” e “Produto”, permitindo o registro de múltiplos itens em uma mesma venda, seguindo um padrão comum em sistemas comerciais. Já a classe **Pagamento** foi adicionada a partir da análise do fluxo detalhado do caso de uso “Registrar Venda”, representando a etapa de confirmação financeira associada à venda. Portanto, parte da modelagem veio diretamente dos casos de uso, enquanto outras classes surgiram de padrões de análise típicos em sistemas de gestão comercial, assegurando integridade e coerência no modelo de domínio. 

## 2. Prototipação
- Telas (lo-fi):
<img width="1766" height="487" alt="image" src="https://github.com/user-attachments/assets/3a0ab9e4-ee6f-4a30-85fd-d0a4c0171968" />

### 2.1 Descrição do protótipo

#### **Tela Login**:
- Campo de texto Usuário
- Campo de texto Senha
- Botão Entrar
- Link Esqueci minha senha
**Objetivo:** Permitir que o usuário acesse o sistema de forma segura, validando suas credenciais. O link de recuperação de senha garante acessibilidade em caso de perda de acesso. 

#### **Tela Dashboard:**
- Botões de navegação: Registrar Venda, Cadastrar Produto, Consultar Estoque,Relatórios, Histórico de Compras
**Objetivo:** Centralizar o acesso às principais funcionalidades do sistema, de acordo com o perfil do usuário (administrador, vendedor, estoquista ou cliente). É a tela inicial após o login, funcionando como hub de navegação. 

#### **Tela Registro de Venda**
- Campo para seleção/identificação do Cliente
- Lista de campos para selecionar Produtos (com quantidades)
- Exibição do Total da Venda
- Botão Confirmar Venda
**Objetivo:** Facilitar o processo de vendas, registrando os itens adquiridos por um cliente e calculando automaticamente o valor total. O botão finaliza a operação e aciona a atualização do estoque.

#### **Tela Cadastro de Produto**
- Campo Nome
- Campo Descrição
- Campo Preço
- Campo Quantidade
- Botões Salvar e Cancelar
**Objetivo:** Permitir que o administrador cadastre ou atualize produtos no sistema. O botão “Salvar” grava as informações no banco de dados e o “Cancelar” descarta as alterações. 

https://www.figma.com/design/FBCZaGX186gYL0BY9GkPdQ/TG2?node-id=0-1&t=mJns8WYWoBPadx2I-1

