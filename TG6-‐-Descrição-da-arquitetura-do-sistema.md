# Arquitetura Utilizada: Arquitetura em Camadas

Para representar a organização estrutural do sistema de gerenciamento da clínica de 
fisioterapia, foi utilizada a Arquitetura em Camadas (Layered Architecture) como 
base. Esse modelo é amplamente empregado em sistemas corporativos e promove 
uma clara separação de responsabilidades, facilitando manutenção, evolução e 
testes.

A arquitetura está dividida em cinco camadas/pacotes principais:

---

## 1. Camada de Apresentação (UI)

Responsável pela interface com o usuário (paciente, fisioterapeuta e administrador).  
Não contém regras de negócio — apenas solicita serviços da camada de aplicação.

---

## 2. Camada de Aplicação

Coordena os casos de uso do sistema.  
Contém serviços como:

- Autenticação  
- Agendamento  
- Disponibilidade  
- Notificação  
- Log  

Ela implementa a lógica de orquestração e utiliza as interfaces da camada de domínio.

---

## 3. Camada de Domínio

Define as interfaces e contratos principais do sistema, representando regras de 
negócio abstratas.  
Nela estão as interfaces:

- IAutenticacaoService  
- IAgendamentoService  
- IDisponibilidadeService  
- INotificacaoService  
- ILogService  
- IConsultaRepository  

Essa camada não conhece detalhes técnicos de infraestrutura.

---

## 4. Camada de Infraestrutura

Implementa os repositórios, mecanismos de persistência e serviços técnicos.  
Exemplos:

- ConsultaRepository  
- DatabaseConnection  

A infraestrutura implementa as interfaces do domínio.

---

## 5. Gateways Externos

Responsável pela comunicação com serviços externos como e-mail, SMS ou push.  
Representado por:

- MensagemGateway

---

### Resumo das Camadas

1. Camada de Apresentação (UI)  
2. Camada de Aplicação  
3. Camada de Domínio  
4. Camada de Infraestrutura  
5. Gateways Externos

<img width="1349.375" height="625" alt="mermaid-diagram-2025-11-23-184613" src="https://github.com/user-attachments/assets/d67bd141-5f8b-4d97-86a3-1c074125fe43" />

