# Visão de Alto Nível da Arquitetura – Diagrama de Componentes

A arquitetura de alto nível do sistema de gerenciamento de clínicas de fisioterapia pode ser compreendida a partir de um **diagrama de componentes**, que evidencia os módulos principais do sistema, suas responsabilidades e as interfaces utilizadas para a comunicação entre eles. Essa representação complementa o diagrama de sequência e reforça a aplicação dos padrões GRASP na definição das dependências e responsabilidades internas.

---

## Diagrama de Componentes do Sistema de Gerenciamento de Clínicas de Fisioterapia

![Diagrama em branco - Página 1-3](https://github.com/user-attachments/assets/63d21121-8aeb-4bc8-90cf-afdd0101ee90)

---

# 1. Visão Geral da Arquitetura por Componentes

A arquitetura foi organizada em camadas lógicas, destacando os componentes responsáveis pela interface com o usuário, aplicação, domínio e infraestrutura. Cada módulo expõe e consome interfaces específicas, garantindo baixo acoplamento, alta coesão e flexibilidade para evolução do sistema.

---

# 2. Componentes da Arquitetura e Motivações das Conexões

## 2.1. Componente Aplicativo

O **Aplicativo** representa a camada de interface do usuário (paciente, fisioterapeuta e administrador). Ele não executa regras de negócio complexas; sua função é solicitar serviços à camada de aplicação.

### 2.1.1. Conexão com o Módulo de Autenticação (`IAutenticacaoService`)

O Aplicativo consome a interface `IAutenticacaoService`, fornecida pelo Módulo de Autenticação, para executar login, validar credenciais e controlar permissões de acesso.

**Motivo da conexão:**  
Garantir segurança e isolar a lógica de autenticação em um módulo especializado, promovendo baixo acoplamento.

### 2.1.2. Conexão com o Módulo de Agendamento (`IAgendamentoService`)

O Aplicativo consome a interface `IAgendamentoService` sempre que um usuário solicita a criação, cancelamento ou consulta de um agendamento.

**Motivo da conexão:**  
Centralizar no Módulo de Agendamento toda a orquestração do caso de uso principal, seguindo o padrão GRASP *Controller*.

---

## 2.2. Módulo de Agendamento

O **Módulo de Agendamento** coordena o fluxo completo de marcação de consultas. Ele atua como controlador central, integrando serviços especializados.

### 2.2.1. Conexão com o Módulo de Autenticação

O módulo consome novamente a interface `IAutenticacaoService`.

**Motivo da conexão:**  
Validar permissões e o contexto do usuário durante operações sensíveis, mantendo segurança e coesão.

### 2.2.2. Conexão com o Serviço de Disponibilidade (`IDisponibilidadeService`)

O módulo utiliza essa interface para verificar horários disponíveis.

**Motivo da conexão:**  
Delegar a verificação de disponibilidade a um serviço especializado, seguindo o padrão GRASP *Information Expert*.

### 2.2.3. Conexão com o Repositório de Consultas (`IConsultaRepository`)

O módulo consome essa interface para persistir e recuperar consultas.

**Motivo da conexão:**  
Aplicar o padrão GRASP *Creator* e separar responsabilidades entre criação e persistência de dados.

### 2.2.4. Conexão com o Serviço de Notificação (`INotificacaoService`)

O módulo consome essa interface para enviar confirmações e alertas aos usuários.

**Motivo da conexão:**  
Delegar envio de notificações a um serviço técnico especializado, caracterizando *Pure Fabrication*.

### 2.2.5. Conexão com o Serviço de Log (`ILogService`)

O módulo utiliza essa interface para registrar ações de auditoria.

**Motivo da conexão:**  
Garantir rastreabilidade e manter o registro de eventos em um serviço dedicado.

---

## 2.3. Serviço de Disponibilidade

O **Serviço de Disponibilidade** fornece a interface `IDisponibilidadeService`.

**Motivo da existência:**  
Concentrar regras de negócio sobre horários e agendas, melhorando manutenção e coesão.

---

## 2.4. Repositório de Consultas

O **Repositório de Consultas** fornece a interface `IConsultaRepository` e atua como intermediário entre domínio e infraestrutura.

### 2.4.1. Conexão com o Banco de Dados Clínico (`IDatabaseConnection`)

O repositório consome essa interface para executar operações de banco de dados.

**Motivo da conexão:**  
Encapsular o armazenamento físico e permitir a troca de tecnologias sem afetar módulos superiores (padrão *Protected Variations*).

---

## 2.5. Serviço de Notificação

O **Serviço de Notificação** fornece a interface `INotificacaoService` e se responsabiliza pelo envio de mensagens e alertas.

### 2.5.1. Conexão com Gateways Externos (`IMensagemGateway`)

O serviço consome a interface `IMensagemGateway` para integrar serviços externos de e-mail, SMS e notificações push.

**Motivo da conexão:**  
Isolar dependências externas e permitir substituição de provedores sem modificar a lógica interna (GRASP *Indirection*).

---

## 2.6. Serviço de Log

O **Serviço de Log** fornece a interface `ILogService`, permitindo que outros módulos registrem eventos relevantes.

**Motivo da conexão:**  
Centralizar auditoria e rastreamento do sistema, evitando duplicação de lógica.

---

# 3. Conclusão da Arquitetura por Componentes

O diagrama de componentes demonstra a estrutura modular do sistema, na qual cada componente possui interfaces bem definidas para consumo e fornecimento de serviços. A presença de dependências justificadas, mediadas por interfaces, evidencia a adoção de princípios como baixo acoplamento, alta coesão, proteção contra variações e clara especialização de responsabilidades.

Esses aspectos garantem uma arquitetura sólida, escalável e consistente, permitindo a evolução segura do sistema ao longo do tempo.
