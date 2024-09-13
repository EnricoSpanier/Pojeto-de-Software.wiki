# Casos de Uso - Cinema

## Atores
- Atendente
- Cliente
- Atendente do Bomboniere

## Casos de Uso

### Compra de Ingresso
**Ator Principal:** Cliente  
**Descrição:** O Cliente deseja comprar um ingresso para um filme.  
**Fluxo Principal:**
1. O Cliente acessa o sistema de reservas.
2. O Cliente seleciona o filme e a sessão desejada.
3. O Cliente escolhe os assentos disponíveis.
4. O Cliente fornece as informações de pagamento.
5. O Atendente confirma a compra e emite o ingresso.
6. O Cliente recebe a confirmação da compra e o ingresso.

**Fluxo Alternativo:** 
- Se o pagamento não for aprovado, o Cliente é notificado e solicitado a tentar novamente.

### Cancelar Ingresso
**Ator Principal:** Cliente  
**Descrição:** O Cliente deseja cancelar um ingresso que comprou anteriormente.  
**Fluxo Principal:**
1. O Cliente acessa o sistema de reservas.
2. O Cliente localiza o ingresso que deseja cancelar.
3. O Cliente solicita o cancelamento.
4. O Atendente confirma o cancelamento e processa o reembolso, se aplicável.
5. O Cliente recebe a confirmação do cancelamento.

**Fluxo Alternativo:**
- Se o ingresso estiver fora do período de cancelamento permitido, o Cliente é notificado da impossibilidade de cancelamento.

### Compra de Bomboniere
**Ator Principal:** Cliente  
**Descrição:** O Cliente deseja comprar itens de bomboniere.  
**Fluxo Principal:**
1. O Cliente acessa o sistema de bomboniere.
2. O Cliente seleciona os itens desejados.
3. O Cliente fornece as informações de pagamento.
4. O Atendente do Bomboniere confirma a compra e prepara os itens.
5. O Cliente recebe a confirmação da compra e retira os itens no balcão.

**Fluxo Alternativo:**
- Se o pagamento não for aprovado, o Cliente é notificado e solicitado a tentar novamente.

### Cancelar Bomboniere
**Ator Principal:** Cliente  
**Descrição:** O Cliente deseja cancelar uma compra de itens de bomboniere.  
**Fluxo Principal:**
1. O Cliente acessa o sistema de bomboniere.
2. O Cliente localiza a compra que deseja cancelar.
3. O Cliente solicita o cancelamento.
4. O Atendente do Bomboniere confirma o cancelamento e processa o reembolso, se aplicável.
5. O Cliente recebe a confirmação do cancelamento.

**Fluxo Alternativo:**
- Se a compra estiver em um estágio onde o cancelamento não é mais possível, o Cliente é notificado da impossibilidade de cancelamento.


![Diagrama Casos de Uso - Projeto de Software](https://github.com/user-attachments/assets/316a6b93-e111-47cc-a0ab-2d1833476639)
