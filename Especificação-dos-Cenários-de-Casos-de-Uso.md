## Diagrama de Casos de Uso
![Diagrama Projeto v1_2 drawio (1)](https://github.com/Marina-Martin/ProjetoTredecim/assets/106118021/7847227a-a390-40cd-b74d-b72fc2eed6f1)


## Regras de Negócio

Regras iniciais para o bom funcionamento do sistema:

- **RN01 →** Não podem ocorrer alterações nas especificações do pedido após o pagamento.
- **RN02 →** Não podem ocorrer alterações no pedido após o início da montagem.
- **RN03 →** Um pedido só pode ser montado após a aprovação do pagamento.

## Documentação do MCU

Nosso sistema possui os seguintes atores:

- Cliente: Responsável por utilizar o sistema, consumidor final.
- Consultor: Ator responsável por planejar orçamentos, montagem e despachar pedidos;
- Instituição Financeira: Responsável por receber e administrar pagamentos.
- Transportadora: Ator responsável pela entrega dos pedidos;

---

### Cliente

**1. Fazer Pedido (CSU00)**

- **Sumário →** Criação de um pedido novo dentro do sistema
- **Ator Primário →** Cliente
- **Pré-condições:**
    - O usuário deve estar registrado no sistema (log in)
- **Fluxo Principal:**
    1. O cliente deve iniciar um pedido;
    2. O cliente deve preencher um formulário, descrevendo as necessidades e expectativas com o PC;
    3. Preenche a faixa de preço disponível para o projeto;
    4. Verifica informações e inicia o processo de um pedido.
- **Pós-condições:** O pedido é aberto e enviado para o Consultor.

**2. Aprovar e Contratar (CSU01)**

- **Sumário →** O usuário deve aprovar o orçamento enviado pelo Consultor e assinar o contrato digital.
- **Ator primário →** Cliente
- **Ator secundário →** Consultor
- ********************************Ator terciário →******************************** Instituição Financeira
- **Pré-condições:**
    - O Consultor precisa ter enviado um orçamento para o Cliente;
- **Fluxo Principal:**
    1. O cliente deve ler o orçamento enviado pelo Consultor;
    2. O cliente aprova o orçamento no sistema;
    3. O sistema gera um contrato com os combinados do orçamento e os dados do cliente;
    4. O cliente assina digitalmente o contrato.
    5. Um link para pagamento de um sinal, gerado pela Instituição Financeira, é enviado ao cliente. 
- **Fluxo Alternativo 2:** Cliente recusou a proposta
    1. O pedido volta para a etapa de Propor Orçamento.
- **Pós-condição:** . O cliente efetua o pagamento da entrada do PC.

**3. Acompanhar Pedido (CSU02)**

- **Sumário →** O usuário acessa o sistema para acompanhar o andamento do pedido.
- **Ator Primário →** Cliente
- **Pré-condições:**
    - O usuário deve estar registrado no sistema (log in);
    - O usuário deve possuir algum pedido atrelado a sua conta, independente da situação do mesmo;
- **Fluxo Principal:**
    1. O cliente deve acessar a área de pedidos;
    2. Escolher um dos pedidos;
    3. Acompanhar o andamento do pedido. Visualizando a situação e código de rastreio quando disponível.
- **Pós-condições:** O sistema mostra o status do pedido selecionado.

**4. Alterar Pedido (CSU03)**

- **Sumário →** Alteração do pedido, por parte do cliente
- **Ator Primário →** Cliente
- **Pré-condições:**
    - O usuário deve estar registrado no sistema (log in);
    - O pedido ainda não teve o pagamento aprovado;
- **Fluxo Principal:**
    1. O cliente abre um protocolo para alterar o pedido;
    2. Listar as mudanças que gostaria que fossem feitas;
- **Pós-condições:** O pedido alterado é enviado ao Consultor.
- **Regras de Negócio:** (RN01) Não podem ocorrer alterações nas especificações do pedido após o pagamento.

**5. Cancelar o Pedido (CSU04)**

- **Sumário →** O cliente cancela o pedido feito
- **Ator primário →** Cliente
- **Ator secundário →** Consultor
- ********************************Ator terciário →******************************** Instituição Financeira
- **Pré-condições:**
    - Um pedido foi feito e aprovado;
    - O processo de montagem ainda não teve início;
- **Fluxo Principal:**
    1. Cliente solicita o cancelamento do pedido;
    2. O consultor verifica o estado do pedido;
    3. Consultor realiza o cancelamento do pedido;
    4. Instituição Financeira reembolsa o valor do pedido ao cliente;
- **Fluxo Alternativo:** O pedido já foi montado e não pode ser cancelado
    - O consultor não cancela o pedido e informa o cliente;
- **Pós-condição:** O pedido é cancelado e a compra estornada.
- **Regras de Negócio:** (RN02) Não podem ocorrer alterações no pedido após o início da montagem.

**6. Confirmar Entrega (CSU05)**

- **Sumário →** Ao receber o PC da transportadora, o entregador fará o cliente assinar um Termo de Recebimento. Esse Termo é enviado pela Transportadora ao Sistema.
- **Ator primário →** Cliente
- **Ator secundário →** Transportadora
- **Pré-condições:**
    - O pedido precisa ter saído para entrega pela Transportadora.
- **Fluxo Principal:**
    1. Pedido é entregue;
    2. Cliente assina Termo de Recebimento;
    3. Entregador faz Cliente assinar o termo;
    4. Entregador (Representante Transportadora) envia termo via sistema. 
- **Pós-condição:** O recebimento do produto é confirmado.

### Consultor

**1. Propor Orçamento (CSU06)**

- **Sumário →** O Consultor envia uma proposta de produto ao cliente
- **Ator primário →** Consultor
- **Ator secundário →** Cliente
- **Pré-condições:**
    - O pedido está aberto;
    - O formulário de necessidades do cliente foi preenchido.
- **Fluxo Principal:**
    1. Consultor elabora um projeto e faz um orçamento;
    2. Envia orçamento ao cliente;
- **Pós-condição:** O cliente recebe o orçamento para análise.

**2. Despachar Pedido (CSU07)**

- **Sumário →** O pedido é despachado para a transportadora, que cuidará de levá-lo a seu destino final.
- **Ator primário →** Consultor
- **Ator secundário →** Transportadora
- **Pré-condições:**
    - O pedido teve sua montagem concluída
- **Fluxo Principal:**
    1. Consultor despacha o pedido para a Transportadora;
    2. Transportadora envia código de rastreamento e cuida da entrega para o Cliente.
- **Pós-condição:** O pedido é enviado e o código de rastreamento é atualizado no sistema.

### Instituição Financeira

**1. Receber Pagamento (CSU08)**

- **Sumário →** Ocorre em dois momentos distintos. Em um primeiro momento a Instituição recebe uma garantia do pagamento completo e debita apenas uma entrada para o serviço ser realizado. Em um segundo momento, após a confirmação de entrega, será debitado o restante do valor.
- **Ator Primário →** Instituição Financeira
- ******************************************Ator Secundário →****************************************** Cliente
- **Pré-condições:**
    - O cliente faz uma garantia do pagamento.
- **Fluxo Principal:**
    1. O cliente efetua o pagamento na plataforma da Instituição Financeira;
    2. Instituição verifica informações e aprova o pagamento.
    3. Debita do valor total apenas uma entrada.
- **********Fluxo Alternativo 2:********** Pagamento foi recusado
    1. O pedido é cancelado.
- **********Fluxo Alternativo 3:********** Entrega já foi confirmada
    1. Instituição debita o restante do valor contratado. 
- **Pós-condições:** O pedido é dado como pago (Entrada e/ou pagamento completo).