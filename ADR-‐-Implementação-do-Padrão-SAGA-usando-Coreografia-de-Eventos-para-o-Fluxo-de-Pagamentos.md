### Contexto
No sistema de pedidos e pagamentos de um estabelecimento de alimentação, os clientes fazem pedidos através de uma interface, escolhem os itens, acompanham o status de preparação e efetuam pagamentos via gateway de pagamentos. O sistema é composto por diversos microsserviços, incluindo serviços de pedidos, pagamento e acompanhamento.

Para garantir a consistência dos dados e a integridade das transações distribuídas, é necessário adotar uma abordagem que coordene as ações desses serviços de forma eficaz.

### Decisão
Implementar o padrão SAGA usando coreografia de eventos para coordenar as transações distribuídas entre os microsserviços, sem utilizar orquestração centralizada.

### Justificativa

1. **Transações Distribuídas:**
   - O fluxo de pedidos e pagamentos envolve múltiplos serviços que precisam coordenar ações para garantir a consistência dos dados. A coreografia de eventos permite que cada serviço execute suas operações e comunique seu estado atual através de eventos.

2. **Desacoplamento:**
   - A coreografia de eventos promove um alto grau de desacoplamento entre os serviços. Cada serviço é autônomo, escuta eventos de interesse e reage a eles, reduzindo a dependência direta entre os serviços e eliminando a necessidade de um orquestrador central.

3. **Escalabilidade e Resiliência:**
   - A ausência de um ponto único de falha (como um orquestrador centralizado) aumenta a resiliência do sistema. Se um serviço falhar, outros serviços podem continuar funcionando, e a falha pode ser tratada de forma isolada. Além disso, cada serviço pode ser dimensionado de forma independente, melhorando a escalabilidade do sistema.

4. **Simplicidade na Coordenação:**
   - A coreografia simplifica a coordenação das transações distribuídas, pois cada serviço é responsável por publicar e reagir a eventos específicos. Isso facilita a manutenção e evolução do sistema, permitindo que novos serviços sejam adicionados ou modificados sem impactar os serviços existentes.

5. **Consistência Eventual:**
   - O padrão SAGA com coreografia de eventos permite que o sistema alcance um estado consistente eventualmente. Cada serviço realiza suas operações de forma independente e, em caso de falhas, pode publicar eventos compensatórios para desfazer ações anteriores, garantindo a integridade dos dados.

### Consequências
- **Positivas:**
  - Alta disponibilidade e resiliência do sistema devido à eliminação de um ponto único de falha.
  - Melhor escalabilidade, pois cada serviço pode ser dimensionado independentemente.
  - Facilidade na manutenção e evolução do sistema, permitindo adições e modificações sem impacto significativo.

- **Negativas:**
  - Aumenta a complexidade do desenvolvimento, pois cada serviço precisa gerenciar seus próprios eventos e reagir adequadamente.
  - Dificuldade potencial na depuração e rastreamento de problemas, pois não há uma visão centralizada das transações.

### Alternativas Consideradas
1. **Orquestração Centralizada:**
   - Implementar um serviço orquestrador centralizado para gerenciar a sequência de operações. Esta abordagem foi rejeitada devido à introdução de um ponto único de falha e ao acoplamento mais forte entre os serviços, limitando a escalabilidade e a resiliência.

2. **Transações Tradicionais:**
   - Utilizar transações ACID tradicionais para garantir a consistência dos dados. Esta abordagem foi considerada impraticável devido à natureza distribuída do sistema e à necessidade de alta disponibilidade e escalabilidade.

### Decisão Final
Implementar o padrão SAGA usando coreografia de eventos entre os microsserviços para coordenar as transações distribuídas no fluxo de pedidos e pagamentos. Esta abordagem promove desacoplamento, escalabilidade e resiliência, garantindo a consistência eventual dos dados e a integridade das transações.

---
### Fluxo de pagamento - Sucesso
![](https://github.com/Fiap-Tech-Challenge-G27/lanchonete-wiki/blob/main/Fluxo%20de%20pagamento-Fluxo%20de%20pagamento%20-%20Sucesso.drawio.png?raw=true)

### Fluxo de pagamento - Falha
![](https://github.com/Fiap-Tech-Challenge-G27/lanchonete-wiki/blob/main/Fluxo%20de%20pagamento-Fluxo%20de%20pagamento%20-%20Falha.drawio.png?raw=true)