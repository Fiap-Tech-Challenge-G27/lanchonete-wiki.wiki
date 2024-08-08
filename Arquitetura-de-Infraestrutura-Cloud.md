## Desenho de Arquitetura
![](https://github.com/Fiap-Tech-Challenge-G27/lanchonete-wiki/blob/main/Fluxo%20de%20pagamento-Infra.drawio.png?raw=true)

## Componentes de Arquitetura

### 1. Amazon API Gateway
- **Função:** Atua como o ponto de entrada para as solicitações externas, direcionando-as para o balanceador de carga. Ele expõe as APIs RESTful que são consumidas pelos clientes ou por outros serviços.

### 2. Application Load Balancer
- **Função:** O Application Load Balancer distribui as solicitações recebidas do API Gateway para os nós do cluster do Amazon EKS, garantindo alta disponibilidade e escalabilidade.

### 3. Amazon EKS (Elastic Kubernetes Service)
- **Função:** O Amazon EKS gerencia os containers Docker que compõem os microserviços da aplicação. Ele provisiona e gerencia os nós de EC2 para executar os pods (grupos de containers) do Kubernetes.

### 4. EC2 Nodes
- **Função:** Esses nós são as instâncias de EC2 que compõem o cluster de Kubernetes, onde os microserviços são executados dentro de containers Docker.

### 5. Microserviços (ms-producao, ms-cliente, ms-pagamento)
- **Função:** Estes microserviços são executados em containers Docker dentro do Amazon EKS.
  - **ms-producao:** Interage diretamente com o banco de dados Amazon RDS para operações relacionadas à produção.
  - **ms-cliente:** Interage com o Amazon DocumentDB para gerenciar dados relacionados a clientes.
  - **ms-pagamento:** Responsável por processar os pagamentos e publicar eventos no Amazon SNS.
  - **gateway-de-pagamentos:** Simulação de um serviço externo que é acionado por meio de chamada de API retornando com webhook para processar transações de pagamento.

### 6. Amazon RDS (Relational Database Service)
- **Função:** Um serviço gerenciado de banco de dados relacional, que armazena os dados relacionados à produção e gerenciamento pedidos da lanchonete. Ele é acessado pelo microserviço ms-producao.

### 7. Amazon DocumentDB
- **Função:** Um banco de dados gerenciado compatível com MongoDB, utilizado para armazenar dados relacionados a clientes. O microserviço ms-cliente interage com ele.

### 8. Amazon SNS (Simple Notification Service)
- **Função:** Utilizado para o envio de eventos entre microserviços e outros sistemas. Ele facilita a comunicação assíncrona entre os serviços.
  - **Eventos:** Ms-producao e ms-pagamento publicam eventos no SNS, que então notifica outros serviços ou sistemas que se inscrevem para esses eventos.
  - **Webhook:** O Amazon SNS também pode acionar webhooks, como o "gateway-de-pagamentos", para notificar sistemas externos ou processar ações subsequentes.

## Fluxo de Dados

1. **Recepção de Solicitações:** O Amazon API Gateway recebe as solicitações e as encaminha para o Application Load Balancer.
2. **Distribuição para Microserviços:** O Application Load Balancer distribui as solicitações para os microserviços executados no cluster Amazon EKS.
3. **Processamento e Armazenamento:** 
   - O ms-producao interage com o Amazon RDS para operações de produção e pedidos.
   - O ms-cliente interage com o Amazon DocumentDB para operações de clientes.
   - O ms-pagamento publica eventos no Amazon SNS.
4. **Comunicação de Eventos:** O Amazon SNS distribui os eventos para os microserviços e sistemas inscritos.

## Considerações Finais

Esta arquitetura proporciona uma solução escalável, robusta e orientada a eventos, capaz de lidar com alto volume de transações e comunicações entre microserviços. Ao utilizar serviços gerenciados da AWS como EKS, RDS, DocumentDB e SNS, a infraestrutura é otimizada para fornecer alta disponibilidade e eficiência operacional.