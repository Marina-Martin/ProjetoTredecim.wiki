## Diagrama de Classes

![Diagrama de classe drawio (2)](https://github.com/Marina-Martin/ProjetoTredecim/assets/106118021/2ebee0ff-7abe-405d-8756-350540f4b181)

## Dicionário do modelo

* Cliente: Representa um cliente.
* Pedido: Representa um pedido feito pelo cliente.
* Consultor: Representa um consultor de pedidos.

## Associações entre as classes

* Associação entre Cliente e Pedido: um cliente faz um pedido.
* Associação entre Consultor e Pedido: um consultor gerencia zero ou muitos pedidos.

## Atributos das classes

### Cliente
* Nome
* Email
* Endereço

### Pedido
* Número do pedido
* Data do pedido
* Orçamento

### Consultor
* Nome