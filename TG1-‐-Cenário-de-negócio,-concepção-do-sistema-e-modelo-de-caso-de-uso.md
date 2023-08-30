# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

### Cenário de negócio / Concepção:

1) O App de Delivery da Pizzaria PPTF foi inicialmente pensado a partir da oportunidade da expansão de negocio da Pizzaria de origem, em conjunto com a observação da também crescente necessidade mercadológica de sistemas deste tipo com foco no máximo de qualidade, praticidade e eficiência possível, sendo assim, o sistema que opere desde a fase de atendimento, processamento de pedidos até a entrega dos produtos, cobrindo a necessidade de entrega de diversos itens nas casas desses consumidores.  

2) A razão principal para a demanda é o fato das pessoas seja por falta de tempo, ou conforto, pedirem cada vez mais via Delivery, e antes uma operação que geralmente era feito por cliente para o restaurante, via telefone ou contatos do tipo, agora com a popularização de aplicativos de entrega baixados e instalados diretamente no celular, torna-se natural a expansão, acolhimento e oferecimento deste serviço aos clientes da Pizzaria PPTF, ou à um possível publico que venha a conhecer por meio deste app.

3) O Software utiliza-se de uma interface gráfica para direcionar os clientes as principais funcionalidades do sistema, sendo possível iniciar uma conta e realizar log-in, procurar o tipo de produto específico em sua respectiva sessão de categoria (pizzas, massas, bebidas e sobremesas), além de navegar pelo cardápio, o cliente poderá utilizar o sistema de carrinho de compras, uma sessão que registra o histórico de pedidos feitos e permite acompanhar os que se encontram em solicitação. Além disso, o sistema conta com um sistema de pagamento interno, onde após a confirmação da ordem de pedido, será possível ser escolhido um dos métodos de pagamentos (Pix ou Cartão) a serem efetuados por parte do cliente, o sistema então registra o pagamento e gera a nota a ser emitida junto da entrega do produto.

4) Os cliente de solicitação da criação do sistema pode ser definido como a própria empresa da Pizzaria PPTF, e os usuários serão todos os consumidores utilizadores do app, tendo registrado por meio do sistema de identificação (log-in) seus nomes, endereços favoritos, telefone e métodos de pagamentos favoritos. Além disso, há envolvido no software um sistema de autorização de pagamento, tendo seu acesso incluído em qualquer seja a opção de pagamento desejada na hora da compra. Há também o gerente administrador, que tem acesso a utilização de operações para verificar, monitorar e controlar o caixa da Pizzaria, por fim há o acesso especial aos órgãos governamentais fiscalizadores de tributos.

5) Os critérios de qualidade para o bom funcionamento do software de Delivery da Pizzaria PPTF estão principalmente direcionados incialmente para a estabilidade e segurança dos sistemas, é necessário que o sistema esteja preparado para lidar com problemas de sobrecarga ou falta de estoque, não gerando complicações ou cancelamentos de pedidos, e sempre armazenando os dados pessoais e de pagamento dos clientes de forma protegida e sigilosa. É necessário implementar-se também uma interface gráfica intuitiva, e com boa resposta de funcionamento, facilitando então o processo de navegação, escolha, confirmação e acompanhamento de pedido por parte do usuário.

### Casos de uso de forma resumida:

Caso de Uso: Acompanhar Pedido em Tempo Real

Ator: Cliente

Descrição: O cliente loga no aplicativo e navega até a seção "Meus Pedidos". Ele seleciona um pedido em andamento e pode acompanhar o status em tempo real, desde a preparação até a entrega. O sistema exibe atualizações como "Preparando", "Saiu para Entrega" e "Entregue".
************************************************
Caso de Uso: Preparar Pedido

Ator: Funcionário

Descrição: O funcionário da pizzaria recebe um pedido confirmado no sistema. Ele acessa os detalhes do pedido, prepara a pizza de acordo com as especificações do cliente, embala o pedido de forma adequada e informa ao sistema que o pedido está pronto para a entrega.
************************************************
Caso de Uso: Atualizar Status do Pedido

Ator: Funcionário

Descrição: O funcionário responsável por preparar os pedidos atualiza o status de um pedido no sistema conforme o progresso da preparação. Os status incluem "Preparando", "Aguardando Entrega" e "Pronto para Entrega". Isso mantém os demais funcionários e o cliente informados sobre o progresso do pedido.
************************************************
Caso de Uso: Pagar

Ator: Cliente

Descrição: O cliente seleciona o método de pagamento desejado, insere os detalhes necessários, confirma a transação e efetua o pagamento do pedido através do sistema de pagamento interno do aplicativo.
************************************************
Caso de Uso: Cancelar Pedido

Ator: Cliente

Descrição: O cliente tem a opção de cancelar um pedido já feito. Ele acessa o pedido em andamento, seleciona a opção de cancelamento e confirma a ação. O sistema registra o cancelamento e atualiza o status do pedido.
************************************************
Caso de Uso: Acessar Histórico de Pedido

Ator: Cliente

Descrição: O cliente pode acessar o histórico de pedidos anteriores feitos através do aplicativo. Ele navega para a seção "Histórico de Pedidos", visualiza a lista de pedidos anteriores e pode obter detalhes sobre cada pedido, como itens solicitados, data e status de entrega.
************************************************
### Especificação de caso de uso:
![image](https://github.com/TalesHernandes/ProjetoDSII/assets/119443598/c807e279-b87d-4bfd-8f31-9dd2751d0986)
![image](https://github.com/TalesHernandes/ProjetoDSII/assets/119443598/bddbe42b-97bb-48c7-b86f-a447f697c509)

### Diagrama de caso de uso
![image](https://github.com/TalesHernandes/ProjetoDSII/assets/119443598/0835755c-a54a-4d6b-90fd-ea55851bf999)



