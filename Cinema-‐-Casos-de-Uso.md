# Diagrama de Casos de Uso: Cinema

## Atores:
1. **Atendente** - Participa em vários processos principais de compra e cancelamento.
2. **Cliente** - Acessa todas as funções, incluindo compra e cancelamento de ingressos.
3. **Gerente do Cinema** - Gerencia as sessões do cinema, adiciona, remove e edita.
4. **Sistema de Pagamento** - Responsável por processar pagamentos, vinculado aos processos de compra.

## Casos de Uso:
1. **Comprar Ingresso** - Relaciona-se com a identificação de assentos livres e envolve pagamento.
2. **Cancelar Ingresso** - O processo de cancelamento envolve reembolso e pode incluir a identificação de assentos. 
3. **Gerenciar Sessões** - Processo de adicionar, remover e editar sessões do cinema.
4. **Acessar Relatório de Vendas** -  Processo em que o gerente acessa informações sobre renda das sessões e ingressos vendidos.

## Relações:
- O **Cliente** e o **Atendente** interagem com os casos de uso de **compra** e **cancelamento** de ingressos e bomboniere.
- O **Atendente da Bomboniere** interage com os casos de uso relacionados à **bomboniere**.
- A **Franquia** está envolvida no processo de **identificação de assentos livres**.
- O **Sistema de Pagamento** está vinculado aos casos de **compra**, tanto de ingressos quanto de bomboniere.

### Dependências:
- A função de **Identificação de assentos livres** está incluída no caso de uso **Comprar Ingresso**.
- A **Identificação de assentos** pode ser necessária para **Cancelar Ingresso**.
- A **Identificação de itens** está incluída no caso de uso **Comprar Bomboniere** e pode ser necessária para o **Cancelar Bomboniere**.


![Diagrama Casos de Uso - Projeto de Software (3)](https://github.com/user-attachments/assets/a3d8be24-6712-4d28-8361-a4b3c9bb0c73)

