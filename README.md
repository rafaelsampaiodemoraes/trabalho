Classe,Atributos,Operações
Livro,"-isbn: string, 
-titulo: string, -edicao: int, -preco: float, 
-estoqueAtual: int","+cadastrarLivro(), 
+atualizarEstoque(quantidade: int), 
+buscarPorISBN(isbn: string)"
Autor,"-id: int, -nome: string, 
-nacionalidade: string","
+cadastrarAutor(), 
+consultarLivros()"
Cliente,"-idCliente: int, 
-nome: string, -cpf: string, -email: string","
+cadastrarCliente(), +buscarHistoricoCompras()"
Venda,"-idVenda: int, -data: date, -valorTotal: 
float, -desconto: float, -cliente: 
Cliente","+registrarVenda(), +calcularTotal(), 
+emitirNF()"
ItemVenda,"-id: 
int, -quantidade: int, -subtotal: float, -livro: Livro",
+calcularSubtotal()
Funcionario,"-idFuncionario: int, -nome: string, 
-cargo: string, -nivelAcesso: int","+login(), +registrarVenda()"
Classe Atributos Operações
Livro -isbn: string, -titulo: string, 
-edicao: int, -preco: float, 
estoqueAtual: int +cadastrarLivro(), 
+atualizarEstoque(quantidade: int), 
+buscarPorISBN(isbn: string)
Autor -id: int, -nome: string, 
-nacionalidade: string +cadastrarAutor(), 
+consultarLivros()
Cliente -idCliente: int, -nome: string, -cpf: string, -email: string 
+cadastrarCliente(), +buscarHistoricoCompras()
Venda -idVenda: int, -data: date, -valorTotal: float, 
-desconto: float, -cliente: Cliente 
+registrarVenda(), +calcularTotal(), +emitirNF()
ItemVenda -id: int, -quantidade: int, 
-subtotal: float, -livro: Livro +calcularSubtotal()
Funcionario -idFuncionario: int, -nome: string, 
-cargo: string, -nivelAcesso: 
int +login(), +registrarVenda()
Ator,Caso de Uso Principal
Gerente,"Gerar Relatórios 
Gerenciais, Gerenciar Usuários, 
Gerenciar Fornecedores."
Vendedor,"Registrar Venda, 
Consultar Estoque, Cadastrar Cliente."
Sistema,"Emitir Alerta de Estoque Baixo, 
Baixar Estoque Automaticamente."
