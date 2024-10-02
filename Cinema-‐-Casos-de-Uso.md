# Diagrama de Casos de Uso: Bilheteria de Cinema

## Atores:
1. **Atendente** - Participa em vários processos principais de compra e cancelamento.
2. **Cliente** - Acessa todas as funções, incluindo compra e cancelamento de ingressos.
3. **Gerente do Cinema** - Gerencia as sessões do cinema, adiciona, remove e edita.
4. **Sistema de Pagamento** - Responsável por processar pagamentos, vinculado aos processos de compra.

## Casos de Uso:
1. **Comprar Ingresso** - Relaciona-se com a identificação de assentos livres e envolve pagamento.
2. **Cancelar Ingresso** - O processo de cancelamento envolve reembolso e pode incluir a identificação de assentos. 
3. **Abrir Caixa** - 
4. **Sangrar Caixa** - 
5. **Fechar Caixa** - 

## Relações:
- O **Cliente** e o **Atendente** interagem com os casos de uso de **compra** e **cancelamento** de ingressos.
- O **Sistema de Pagamento** está vinculado aos casos de **compra**, tanto de ingressos quanto de bomboniere.

### Dependências:
- A função de **Identificação de assentos livres** está incluída no caso de uso **Comprar Ingresso**.



![Diagrama Casos de Uso - Projeto de Software (3)](https://github.com/user-attachments/assets/ae04075a-ce61-4a95-ba3f-2957843e8629)

