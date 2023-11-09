![TG4 DiagramaDeSequencia PPTF-1](https://github.com/TalesHernandes/ProjetoDSII/assets/119443598/771b34b9-75be-4f0c-8d3f-606867cc62fa)

[TG4 DiagramaDeSequencia PPTF.pdf](https://github.com/TalesHernandes/ProjetoDSII/files/13303253/TG4.DiagramaDeSequencia.PPTF.pdf)

Para a produção deste diagrama, os padrões GRASP aplicados foram:
    • Criador
    • Controlador
    • Polimorfismo

O padrão de Criador foi necessário e utilizado para criar um objeto do tipo “Pedido”, fazendo uso dos produtos selecionados pelo ator, no caso, o cliente/usuário e implementados no pedido gerado.

O padrão Controlador foi implementado no intuito de tirar algumas responsabilidades da classe “view”, as quais realmente não são dela, e estabelecer literalmente um controle no sistema. A classe “controller” implementada no nosso sistema executa funções que conversam com sistemas e interfaces externas, como o SGBD (Banco de Dados) e a interface ValidadorPagamento.

O padrão de Polimorfismo tem seu uso implícito no sistema e no diagrama. Sua função se faz presente quando o usuário do sistema deve escolher uma forma de pagamento, podendo levá-lo a operações diferentes dentro do sistema, entretanto, todas elas exercem a mesma finalidade, possibilitar que o cliente pague pelo seu pedido realizado no sistema.
