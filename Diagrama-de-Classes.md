## Diagrama de Classes

![Diagrama de classe drawio](https://github.com/Marina-Martin/ProjetoTredecim/assets/106118021/9d916dd4-035c-4aae-9d7e-ff4a0bcfd266)


## Dicionário do modelo

* Cliente: Representa um cliente.
* Pedido: Representa um pedido feito pelo cliente.
* Consultor: Representa um consultor de pedidos.
* Orçamento: Representa um orçamento feito por um consultor e pertencente a um determinado pedido

## Associações entre as classes

* Associação entre Cliente e Pedido: um cliente faz um pedido.
* Associação entre Consultor e Pedido: um consultor gerencia zero ou muitos pedidos.
* Associação entre Pedido e Orçamento: um pedido pode ter apenas um orçamento
* Associação entre Orçamento e Consultor: um consultor pode realizar orçamentos

## Atributos das classes

### Cliente
* Nome
* Telefone
* CPF
* Email
* Endereço

### Pedido
* Número do pedido
* Orçamento
* Data do pedido
* Status
* Cliente

### Consultor
* Nome

### Orçamento
* Número do pedido
* Valor
* Aprovado
* Data Emissão