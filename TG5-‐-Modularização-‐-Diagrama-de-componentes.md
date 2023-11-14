![02188531-429a-4476-83da-905d99c3084c](https://github.com/TalesHernandes/ProjetoDSII/assets/119443598/4c7491b8-c090-4e14-8d0c-a6278d71d5df)

[TG5 Diagrama Componentes PPTF.pdf](https://github.com/TalesHernandes/ProjetoDSII/files/13352085/TG5.Diagrama.Componentes.PPTF.pdf)

• PizzariaBD – Componente base de dados de informações gerais de estoque, relatório venda e usuários referentes ao sistema. Requere de interface a nenhum componente. Fornece interface para ContasBD.

• ContasBD – Componente base de dados de informações de conta e cliente. Requere de interface PizzariaBD para acessar a base de dados geral. Fornece interface para Autenticador.

• Autenticador – Componente com metodos e classes referentes a segurança, confirmação de usuário e conta, necessário para login. Requere de interface com ContasBD, para comparar informações e confirmar existência de usuário informado. Fornece interface para GerenciadorConta.

• GerenciadorConta – Componente relacionando gerenciamento e controle de ações de contas, registro, e login de usuários (cliente ou funcionário). Requere de interface com Autenticador para manter segurança e confirmar existência dos dados. Requere também de interface com Log para acessar histórico de pedidos relacionados a uma conta. Fornece interface para GerenciadorPagamento.

• GerenciadorPagamento – Componente relacionando gerenciamento e controle de ações relacionadas a pagamento, confirmação e notas. Requere de interface com GerenciadorConta afim de detectar tipo de usuário, dados de pagamento, além de exigir estar autenticado para realização dos mesmos. Requere também de interface com GerenciadorVenda para receber as informações, descrição, preço e quantidade dos itens da transação. Fornece interface para GerenciadorPedido.

• GerenciadorEstoque – Componente relacionando gerenciamento e controle de ações relacionadas ao estoque de produtos e disponibilidade. Requere de interface com PizzariaBD onde os dados relacionados estão armazenados. Fornece interface para GerenciadorVenda.

• GerenciadorVenda – Componente relacionando gerenciamento e controle de ações relacionadas a venda, produtos e carrinho. Requere de interface com GerenciadorEstoque verificando disponibilidade de itens. Fornece interface para GerenciadorPagamento.

• GerenciadorPedido – Componente relacionando gerenciamento e controle de ações relacionadas a pedidos feitos, status, descrição, itens e rastreamento. Requere de interface com GerenciadorPagamento para que verificar o pagamento e aprovação afim de iniciar entrega e contabilizar pedido realizado. Fornece interface para Log.

• Log – Componente relacionando relatórios e histórico de pedidos. Requere de interface com GerenciadorPedido para receber os dados de pedidos realizados. Requere também de interface com PizzariaBD para acessar histórico de pedidos, informações e atualizar entidades do banco de dados. Fornece interface para GerenciadorConta.
