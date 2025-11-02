# TG 4 - Diagrama de Sequência e Aplicação de Padrões GRASP

## Introdução
Esta seção apresenta o diagrama de sequência de projeto, considerando o caso de uso principal do sistema: **Agendamento de Consulta**, e descreve a aplicação dos padrões **GRASP (General Responsibility Assignment Software Patterns)**.  
O objetivo é estruturar adequadamente a distribuição de responsabilidades entre os objetos, garantindo uma arquitetura modular, coesa e de baixo acoplamento, de acordo com as boas práticas de Engenharia de Software orientada a objetos.

A correta definição dessas responsabilidades é essencial para assegurar que o sistema de gerenciamento de clínicas de fisioterapia mantenha estabilidade, escalabilidade e facilidade de manutenção ao lidar com operações sensíveis, como o registro de pacientes, o acompanhamento de tratamentos e o controle de agendamentos clínicos.

---

## 1. Diagrama de Sequência — Caso de Uso Principal: Agendamento de Consulta

O caso de uso selecionado para a representação do diagrama de sequência é o **Agendamento de Consulta**, que constitui o fluxo central do sistema e envolve a interação entre diferentes camadas — interface, aplicação, domínio e infraestrutura. Esse processo demonstra a integração dos componentes de autenticação, validação, agendamento, armazenamento de dados e notificação aos usuários.

<img width="480" height="206" alt="image" src="https://github.com/user-attachments/assets/c145b9f1-e5a9-4cfa-bdd2-67943519eb26" />


No fluxo principal, o **Paciente** inicia sessão através do **Aplicativo (Interface)**, que se comunica com o **Serviço de Autenticação** para validar as credenciais do usuário. Após a autenticação bem-sucedida, o paciente solicita o agendamento, informando os dados necessários (data, horário e fisioterapeuta).  
O **Controller de Agendamento** recebe essa requisição e coordena o processo, acionando o **Serviço de Agendamento**. Este, por sua vez, consulta o **Serviço de Disponibilidade** para verificar se o horário solicitado está livre.  
Uma vez confirmada a disponibilidade, o **Serviço de Agendamento** cria um novo registro no **Repositório de Consultas**. Em seguida, o **Serviço de Log** registra a operação para fins de auditoria, e o **Serviço de Notificação** envia as confirmações ao paciente e ao fisioterapeuta.  
Por fim, o **Aplicativo** apresenta uma mensagem de sucesso ao paciente, concluindo o processo de forma eficiente e segura.

---

## 2. Aplicação dos Padrões GRASP

A aplicação dos padrões **GRASP** tem como propósito garantir que a arquitetura do sistema seja organizada, flexível e aderente aos princípios de design orientado a objetos.  
Esses padrões definem diretrizes para atribuir responsabilidades de maneira equilibrada entre os componentes, evitando dependências excessivas, promovendo reutilização de código e assegurando uma separação clara entre as camadas do sistema.

A tabela a seguir apresenta a forma como cada padrão foi aplicado no projeto e o motivo de sua utilização:

<img width="441" height="593" alt="image" src="https://github.com/user-attachments/assets/3ac21205-8ada-4148-9ede-d4ad1814fb16" />


A aplicação do padrão **Controller** no *Controlador de Agendamento* foi essencial para centralizar a lógica de orquestração do caso de uso, evitando sobrecarga de responsabilidade na interface e garantindo um fluxo de comunicação eficiente entre as camadas.  
O **Information Expert** foi utilizado para atribuir ao *Serviço de Agendamento* e ao *Serviço de Disponibilidade* o conhecimento necessário sobre horários, fisioterapeutas e regras de negócio relacionadas ao processo de marcação de consultas, assegurando que cada componente possua as informações de que realmente precisa para executar suas tarefas.

O padrão **Creator** foi aplicado para garantir que a criação dos objetos de consulta ocorra em um ponto lógico e coeso, evitando dependências desnecessárias entre classes.  
Já a combinação de **Baixo Acoplamento** e **Alta Coesão** permitiu que cada módulo do sistema mantivesse um foco único, com o mínimo de dependência entre eles, tornando a aplicação mais organizada e menos suscetível a erros durante evoluções ou manutenções futuras.

O uso de **Polimorfismo** reforçou a diferenciação entre os perfis de usuário (*paciente*, *fisioterapeuta* e *administrador*), garantindo que cada tipo tenha acesso apenas às operações compatíveis com seu papel.  
A introdução dos padrões **Pure Fabrication** e **Protected Variations** também foi decisiva: o primeiro isolou funcionalidades auxiliares, como o registro de logs e o envio de notificações, enquanto o segundo protegeu o sistema contra falhas ou mudanças externas, permitindo a substituição de componentes tecnológicos sem afetar o restante da aplicação.

---

## 3. Justificativa e Benefícios

A adoção dos padrões **GRASP** trouxe ganhos expressivos à arquitetura e ao comportamento do sistema.  
A aplicação criteriosa desses princípios permitiu atingir uma estrutura lógica clara e modular, com responsabilidades bem definidas e dependências controladas. Essa organização resultou em maior coesão interna, menor acoplamento entre componentes e melhor capacidade de manutenção e evolução do software.

O uso do **Controller** centralizou a lógica do caso de uso, separando a interface do núcleo de regras, o que facilita o reuso do código e reduz o impacto de mudanças futuras.  
O **Information Expert** assegurou que as decisões e cálculos fossem realizados pelas classes que realmente detêm as informações necessárias, fortalecendo a consistência e a integridade dos dados clínicos.  
Já o **Creator**, aliado aos princípios de **Baixo Acoplamento** e **Alta Coesão**, contribuiu para um sistema mais eficiente, com menos redundância e maior clareza nas interações entre objetos.

Esses padrões também reforçaram aspectos não funcionais do sistema, como desempenho, segurança e confiabilidade.  
A aplicação de **Pure Fabrication** e **Protected Variations**, por exemplo, protegeu o sistema contra falhas externas e permitiu a expansão das funcionalidades sem comprometer o núcleo principal, atendendo à necessidade de um software clínico robusto e estável.

Em síntese, a integração dos padrões **GRASP** neste projeto promoveu uma arquitetura limpa, sólida e sustentável, que garante não apenas o correto funcionamento do sistema no presente, mas também sua evolução segura e contínua no futuro.

---

## Conclusão

A elaboração do **diagrama de sequência** e a aplicação dos **padrões GRASP** consolidam a base arquitetural do sistema de gerenciamento de clínicas de fisioterapia.  
Esses elementos foram essenciais para definir uma estrutura coerente, escalável e confiável, onde cada componente possui um papel bem delimitado dentro do processo de desenvolvimento.

A abordagem empregada neste projeto reflete a aplicação prática dos princípios fundamentais da engenharia de software, garantindo um sistema que combina eficiência técnica, robustez estrutural e aderência às boas práticas de design orientado a objetos.  
O resultado é um software com alta manutenibilidade, baixo acoplamento e resistência a falhas, capaz de evoluir com o tempo e atender às demandas crescentes do ambiente clínico.

Em suma, a utilização dos padrões **GRASP** e o detalhamento do fluxo de agendamento formam o alicerce de uma solução moderna e confiável, que atende tanto aos requisitos funcionais quanto às exigências de qualidade estabelecidas na especificação suplementar do projeto.
