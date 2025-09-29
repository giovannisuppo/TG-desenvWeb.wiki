# TG3  

## Especificação Suplementar  

### Histórico de Revisões  

| Versão | Data       | Descrição                                     | Autor                       |
|--------|-----------|-----------------------------------------------|-----------------------------|
| 01     | 27/09/2025 | Primeira minuta de levantamento e especificação de requisitos | Grupo: André, Giovanni e Henrique |

---

## Introdução  

Este documento descreve os requisitos funcionais, não funcionais e regras de negócio do sistema de gerenciamento de clínicas de fisioterapia, conforme evolução do trabalho (TG2). Ele formaliza as necessidades identificadas para o desenvolvimento e manutenção do sistema.  

---

## Funcional  

- **Cadastro de Pacientes** – Permitir o registro de novos pacientes com informações pessoais e clínicas.  
- **Cadastro de Fisioterapeutas** – Gerenciar informações profissionais dos fisioterapeutas.  
- **Plano de Exercícios** – Criar, editar e excluir planos de exercícios individualizados para pacientes.  
- **Execução de Exercícios** – Registrar a execução dos exercícios realizados pelos pacientes.  
- **Agendamento de Consultas** – Permitir agendamento, alteração e cancelamento de sessões.  
- **Acompanhamento de Evolução** – Gerar relatórios de progresso do paciente.  
- **Comunicação** – Permitir troca de mensagens entre paciente e fisioterapeuta.  
- **Login e Autenticação** – Garantir acesso restrito a pacientes e fisioterapeutas.  
- **Gestão Administrativa** – Administrar permissões, usuários e relatórios globais.  

---

## Segurança  

- Autenticação obrigatória para todos os usuários.  
- Alteração periódica de senha.  
- Diferentes níveis de acesso (paciente, fisioterapeuta, administrador).  

---

## Usabilidade  

- Interface intuitiva, acessível em desktop e mobile.  
- Linguagem clara para pacientes não técnicos.  
- Suporte a acessibilidade (cores, fonte, contraste).  

---

## Confiabilidade  

O sistema deve garantir a continuidade dos serviços mesmo em situações de falhas técnicas ou interrupções externas. Em casos de falha de conexão com a internet, o sistema deverá armazenar temporariamente os dados localmente, permitindo que o paciente e o fisioterapeuta continuem utilizando as principais funcionalidades. Assim que a conexão for restabelecida, as informações serão sincronizadas automaticamente com o servidor central, assegurando a integridade dos registros.  

Além disso, serão realizados backups automáticos de forma periódica, minimizando o risco de perda de dados em eventuais falhas críticas ou desastres. Essa abordagem busca oferecer segurança e confiança aos usuários, garantindo que históricos clínicos, planos de exercícios e registros de evolução não sejam comprometidos, mesmo em cenários de instabilidade.  

---

## Desempenho  

O sistema deve oferecer respostas rápidas e eficientes para garantir uma boa experiência tanto para pacientes quanto para fisioterapeutas. As operações principais, como login, cadastro de informações, acesso a planos de exercícios e agendamento de consultas, devem ser executadas em até **dois segundos**, de modo a não comprometer a rotina dos usuários.  

Além disso, relatórios de evolução clínica e desempenho dos pacientes precisam ser gerados em **menos de um minuto**, mesmo em cenários de maior volume de dados.  

Esse desempenho ágil é essencial para assegurar que o sistema seja utilizado de forma contínua no ambiente clínico, onde atrasos podem impactar diretamente a organização do atendimento e a confiança do paciente no serviço prestado.  

---

## Regras de Negócio  

- Apenas fisioterapeutas podem criar e modificar planos de exercícios.  
- Pacientes só podem visualizar seus próprios planos e relatórios.  
- Cancelamentos de consulta devem ser feitos com pelo menos **24h de antecedência**.  
- O sistema deve registrar **logs de todas as alterações** feitas em planos de exercícios.  
- O agendamento deve verificar disponibilidade do fisioterapeuta em tempo real.  
