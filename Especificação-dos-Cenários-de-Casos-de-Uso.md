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

**2. Acompanhar Pedido (CSU01)**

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

**3. Alterar Pedido (CSU02)**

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

**4. Cancelar o Pedido (CSU03)**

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
- **Pós-condição:** O pedido é cancelado e a compra estornada, se possível.
- **Regras de Negócio:** (RN02) Não podem ocorrer alterações no pedido após o início da montagem.

### Consultor

**1. Propor Orçamento (CSU04)**

- **Sumário →** O Consultor envia uma proposta de produto ao cliente, que deve aprovar, requisitar mudanças, ou cancelar o pedido
- **Ator primário →** Consultor
- **Ator secundário →** Cliente
- ********************Ator terciário →******************** Instituição Financeira
- **Pré-condições:**
    - O pedido está aberto;
    - O formulário de necessidades do cliente foi preenchido.
- **Fluxo Principal:**
    1. Consultor elabora um projeto e faz um orçamento;
    2. Envia orçamento ao cliente;
    3. Cliente aprova.
- **********Fluxo Alternativo 2:********** O cliente recusou o orçamento inicial, mas não desistiu do pedido
    1. O cliente informa as mudanças que gostaria ou os pontos que não o agradou;
    2. O consultor recebe o feedback e elabora outro orçamento;
- **Fluxo Alternativo 3:** O cliente recusou o orçamento e desistiu do pedido
    - O pedido é cancelado.
- **Pós-condição:** O pedido vai para a fase de pagamento para a Instituição Financeira.
- **Regras de Negócio:** (RN03) Um pedido só pode ser montado após a aprovação do pagamento.

**2. Despachar Pedido (CSU05)**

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

**1. Receber Pagamento (CSU06)**

- **Sumário →** A Instituição Financeira verifica se o meio de pagamento é válido.
- **Ator Primário →** Instituição Financeira
- ******************************************Ator Secundário → Cliente******************************************
- **Pré-condições:**
    - O cliente efetuou o pagamento após aceitar o orçamento;
- **Fluxo Principal:**
    1. O cliente efetua o pagamento na plataforma da Instituição Financeira;
    2. Verifica informações e aprova o pagamento.
- **********Fluxo Alternativo 2:********** Pagamento foi recusado
    1. O pedido é cancelado.
- **Pós-condições:** O pedido é dado como pago e inicia-se o processo de montagem.