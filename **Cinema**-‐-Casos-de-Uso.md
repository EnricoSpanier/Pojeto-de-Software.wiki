# Diagrama de Casos de Uso: Cinema

## Atores:
1. **Atendente** (roxo) - Participa em vários processos principais de compra e cancelamento.
2. **Cliente** (rosa) - Acessa todas as funções, incluindo compra e cancelamento de ingressos e bomboniere.
3. **Atendente da Bomboniere** (vermelho e roxo) - Envolvido principalmente nas funções relacionadas à bomboniere.
4. **Franquia** (laranja) - Atua no processo de identificação de assentos livres.
5. **Sistema de Pagamento** (verde) - Responsável por processar pagamentos, vinculado aos processos de compra.

## Casos de Uso:
1. **Comprar Ingresso** (verde claro) - Relaciona-se com a identificação de assentos livres e envolve pagamento.
2. **Cancelar Ingresso** (vermelho claro) - O processo de cancelamento pode incluir a identificação de assentos.
3. **Comprar Bomboniere** (laranja claro) - Envolve a identificação de itens e pagamento.
4. **Cancelar Bomboniere** (laranja) - Pode envolver a identificação dos itens.

## Relações:
- O **Cliente** e o **Atendente** interagem com os casos de uso de **compra** e **cancelamento** de ingressos e bomboniere.
- O **Atendente da Bomboniere** interage com os casos de uso relacionados à **bomboniere**.
- A **Franquia** está envolvida no processo de **identificação de assentos livres**.
- O **Sistema de Pagamento** está vinculado aos casos de **compra**, tanto de ingressos quanto de bomboniere.

### Dependências:
- A função de **Identificação de assentos livres** está incluída no caso de uso **Comprar Ingresso**.
- A **Identificação de assentos** pode ser necessária para **Cancelar Ingresso**.
- A **Identificação de itens** está incluída no caso de uso **Comprar Bomboniere** e pode ser necessária para o **Cancelar Bomboniere**.



![Diagrama Casos de Uso - Projeto de Software](https://github.com/user-attachments/assets/316a6b93-e111-47cc-a0ab-2d1833476639)
