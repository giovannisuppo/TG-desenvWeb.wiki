# Visão de Alto Nível – Diagrama de Componentes

Este documento apresenta o **Diagrama de Componentes** do sistema de gerenciamento de clínica de fisioterapia, derivado das responsabilidades e estruturas definidas no TG4. A proposta é mostrar uma visão arquitetural modular, indicando **como os componentes se relacionam** e **por que essas conexões existem**, com foco em baixo acoplamento e alta coesão.

---

## 1. Objetivo do Diagrama de Componentes

O diagrama de componentes mostra **módulos físicos/lógicos** do sistema e as dependências entre eles. Ele representa:

* A separação entre camadas.
* Os componentes que realizam funcionalidade de domínio.
* Os serviços auxiliares isolados por Pure Fabrication.
* Os repositórios como pontos de variação protegida.
* A comunicação entre módulos sem expor detalhes internos.

---

## 2. Componentes do Sistema

### **Interface (Front-End)**

Responsável pela interação com o usuário. Envia requisições ao controller.

### **AgendamentoController**

Controlador que centraliza o fluxo do caso de uso *Agendar Consulta*. Recebe as solicitações da interface e delega para serviços.

### **ModuloAgendamento**

Agrupa as classes do domínio relacionadas ao agendamento, especialmente:

* ServicoAgendamento
* Entidade Consulta

### **ModuloDisponibilidade**

Contém ServicoDisponibilidade, responsável pelas regras de verificação de horários.

### **ModuloPersistencia**

Inclui RepositorioConsultas e interfaces de repositório. É responsável por persistir dados do domínio.

### **ModuloNotificacao**

Componente técnico que fornece envio de e-mails/avisos.

### **ModuloLog**

Responsável pelo registro de operações para auditoria.

### **Banco de Dados**

Armazena informações persistentes do sistema.

---

## 3. Diagrama de Componentes (Descrição Textual)

A representação gráfica será descrita textualmente, seguindo a estrutura UML:

<img width="861" height="386" alt="mermaid-diagram-2025-11-15-114545" src="https://github.com/user-attachments/assets/8675b529-6ba5-48dd-9a76-eb6e008b40e2" />

<img width="861" height="386" alt="mermaid-diagram-2025-11-15-114416" src="https://github.com/user-attachments/assets/6af87e1a-6954-4052-8a03-7dbcaaed9c6c" />

---

## 4. Justificativa das Conexões

A seguir, cada ligação é explicada conforme boas práticas arquiteturais:

### **Interface → AgendamentoController**

A interface não contém lógica de negócio. Toda requisição deve passar pelo controller para aderir ao padrão GRASP *Controller*.

### **AgendamentoController → ModuloAgendamento**

O controller delega a lógica do caso de uso ao serviço especialista (GRASP *Information Expert*). O controller não executa regras, apenas orquestra.

### **ModuloAgendamento → ModuloDisponibilidade**

O serviço de agendamento precisa verificar disponibilidade para validar regras de domínio. A dependência é natural e orientada ao negócio.

### **ModuloAgendamento → ModuloPersistencia**

Após validar um agendamento, o serviço cria o objeto Consulta (padrão *Creator*) e solicita ao repositório que o salve. O repositório encapsula acesso ao banco.

### **ModuloAgendamento → ModuloNotificacao**

Após criação bem-sucedida, notificações são enviadas. Como é uma funcionalidade técnica, é isolada no módulo de notificação.

### **ModuloAgendamento → ModuloLog**

O registro de log faz parte da auditoria e é uma responsabilidade técnica, não de domínio. Por isso está isolado.

### **ModuloPersistencia → Banco de Dados**

O repositório se conecta ao banco, mas nenhuma outra camada acessa diretamente a base. Isso protege contra variações (GRASP *Protected Variations*).

---

**Diagrama de Componentes – Visão Arquitetural**

<img width="950" height="500" alt="mermaid-diagram-2025-11-15-114007" src="https://github.com/user-attachments/assets/3f8cd275-2aa2-4c07-aa39-54894748c16b" />

O diagrama de componentes representa a organização modular do sistema, destacando como os componentes interagem e o motivo dessas dependências. A arquitetura enfatiza baixo acoplamento, alta coesão e separação clara entre interface, lógica de domínio, infraestrutura e serviços técnicos.

