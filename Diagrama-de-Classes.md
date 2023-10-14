## Diagrama de Classes

![Diagrama de classe drawio](https://github.com/Marina-Martin/ProjetoTredecim/assets/106118021/9d916dd4-035c-4aae-9d7e-ff4a0bcfd266)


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