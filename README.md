# PjBL · Banco de Dados · AM Consultoria

Repositório destinado ao desenvolvimento do projeto prático (PjBL) da disciplina de Banco de Dados, com foco no ecossistema da Economia do Cuidado. 

Este projeto propõe uma arquitetura de dados relacional para resolver os gargalos de gestão de informações da AM Consultoria, garantindo que o cuidado prestado às instituições assistidas seja contínuo, seguro e livre de falhas operacionais.

## 🎓 Contexto Acadêmico
* **Instituição:** Centro Universitário UNDB
* **Curso:** Engenharia de Software — 3º Período
* **Professor:** Felipe Gomes
* **Integrantes do Squad:** Luis Antonio Arruda Neto, João Vitor Passinho, Luis Felipe Cunha Castro, William de Holanda, Luciano Vitor Carvalho e Helio Levi Morais.

---

## 🏢 O Contexto do Negócio e o Problema

A AM Consultoria, gerida pelo Adriano, foca em estruturar e fortalecer processos dentro de instituições que atendem pessoas em situação de vulnerabilidade (como idosos, crianças e PCDs). O trabalho consiste em diagnosticar falhas de fluxo operacional e organizar a "casa", permitindo que o serviço de cuidado final aconteça de forma humana e estável.

**A Dor:** Atualmente, a carteira de 7 clientes ativos é gerenciada manualmente via cadernos e WhatsApp. Essa fragmentação gera perda de tempo, perda de histórico de visitas e esquecimento de pendências vitais. Em um setor que lida com vidas humanas, a desorganização administrativa do consultor pode refletir diretamente na ponta: a qualidade do cuidado oferecido.

### 🎯 Estudo de Caso: CAPS II Renascer
Para embasar a modelagem, o grupo analisou profundamente o cenário do **CAPS II Renascer**. Este cliente lida com sofrimento psíquico grave e reinserção social. Um erro na passagem de informações ou no acompanhamento de fluxos nesse ambiente pode gerar crises e internações. O sistema visa garantir que o histórico de visitas e pendências não se perca, fortalecendo o cuidado em território.

---

## 🗄️ Escopo e Levantamento de Requisitos

Para resolver essa fragmentação, o banco de dados precisará armazenar e relacionar as seguintes informações críticas:

* **Clientes e Contatos:** Dados essenciais da instituição e os diferentes papéis de contato lá dentro (ex: Diretora da operação vs. Responsável financeiro).
* **Visitas:** Registro temporal (quando, onde) e logs do que aconteceu em cada ida ao cliente.
* **Problemas Identificados:** Tipificação e nível de gravidade de gargalos encontrados na operação do cliente (ex: risco de erro de medicação).
* **Recomendações e Status:** Sugestões feitas pelo consultor, para quem foram direcionadas, e o status de implementação ao longo do tempo.
* **Contratos e Financeiro:** Modelos de cobrança (que variam por cliente), prazos, controle de recebimentos e inadimplência.
* **Entregas e Pendências:** Gestão de tarefas, prazos e controle de concorrência de agendas (para evitar sobreposição de entregas críticas no mesmo dia).

### 🔗 Relacionamentos Principais Mapeados
O modelo Entidade-Relacionamento (MER) baseia-se nas seguintes regras de negócio identificadas na entrevista:
* Um Cliente pode ter vários Contatos.
* Um Diário de Visita pertence a apenas um Cliente.
* Um Combinado (tarefa/acordo) pode estar associado a vários Prazos / Status ao mesmo tempo.
* Um Compromisso pode pertencer à agenda do Adriano ou diretamente à agenda do Cliente.

---

## 📊 Consultas (Queries) Desejadas

A modelagem estrutural do banco visa permitir que, via SQL, o sistema responda rapidamente às seguintes dúvidas operacionais do Adriano:

1. Quais são as tarefas, compromissos e atividades que tenho para esta semana, organizadas por cliente?
2. Quando foi minha última interação com cada cliente e quais pendências ou combinações ficaram definidas nessa ocasião?
3. Quanto cada cliente deve neste mês, considerando valores contratados, pagamentos realizados e pendências financeiras?
4. Quais clientes já pagaram neste mês e quais ainda não efetuaram o pagamento?
5. Quando é a minha próxima visita agendada com cada cliente?