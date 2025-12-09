# trabalho-controle-financeiro
1. Estrutura e Estilo (HTML e  CSS)
Esta seção define o que você vê e como o aplicativo se parece.
•	HTML (Estrutura):
o	Define a estrutura básica: um cabeçalho (<header>) com o título e o saldo, uma seção de listagem de lançamentos (<section class="lancamentos">), e uma seção de formulário (<section class="transacao-form-container">).
o	Onde os dados são exibidos (id="lista-lancamentos" e id="saldo-valor").
o	O formulário (id="form-transacao") coleta a Descrição, Categoria, Tipo e Valor.
•	Tailwind CSS (Estilo):
o	É o responsável pelo design escuro (dark-bg, container-bg, row-bg) e moderno.
o	Define a responsividade (a forma como o layout se adapta a telas pequenas, usando classes como grid-cols-2 md:grid-cols-6).
o	Cria as cores temáticas para entradas (verde, entrada) e saídas (vermelho, saida) para melhor clareza visual.
________________________________________
2. Lógica Funcional (JavaScript)
Esta é a "inteligência" do aplicativo, que processa e exibe os dados.
A. O Fluxo de Dados
1.	Inicialização: Quando a página carrega, o script chama lancamentos = carregarLancamentos() para buscar quaisquer dados salvos. Em seguida, chama atualizarLista() para exibir esses dados e calcular o saldo inicial.
2.	Adição de Novo Lançamento:
o	Ao clicar no botão "Adicionar Lançamento", a função handleFormSubmit(event) é acionada.
o	Ela impede o recarregamento da página (event.preventDefault()).
o	Lê os valores do formulário e cria um novo objeto JavaScript (o novoLancamento).
o	Adiciona este objeto ao array principal (lancamentos.push(novoLancamento)).
o	Chama salvarLancamentos() para guardar a alteração.
o	Chama atualizarLista() para refrescar a interface.
o	Limpa o formulário (formTransacao.reset()).
B. Exibição e Cálculo
•	atualizarLista():
o	Limpa o conteúdo HTML antigo da lista de lançamentos.
o	Percorre o array lancamentos (em ordem inversa, para mostrar os mais recentes no topo).
o	Para cada lançamento, chama criarLinhaLancamento() para gerar o HTML formatado com as cores e o sinal de moeda correto.
o	Chama calcularSaldo() no final.
•	calcularSaldo():
o	Define uma variável saldo = 0.
o	Percorre todos os lançamentos:
	Se o tipo for 'entrada', soma o valor ao saldo.
	Se o tipo for 'saida', subtrai o valor do saldo.
o	Atualiza o elemento id="saldo-valor" com o resultado formatado, definindo a cor verde ou vermelha.
________________________________________
3. Persistência de Dados (localStorage)
Como o aplicativo é totalmente baseado no navegador (e não em um servidor), ele usa o localStorage para salvar os dados de forma simples.
•	localStorage: É um espaço de armazenamento simples e limitado que o seu navegador (Chrome, Edge, Firefox, etc.) oferece para salvar pequenos volumes de dados em seu próprio computador.
•	STORAGE_KEY = 'finantrack_lancamentos': É a "chave" que o aplicativo usa para encontrar seus dados salvos no localStorage.
•	salvarLancamentos(): Pega o array JavaScript (lancamentos), transforma-o em uma string de texto (JSON) e salva essa string no localStorage sob a chave finantrack_lancamentos.
•	carregarLancamentos(): Busca a string salva, transforma-a de volta em um array JavaScript (usando JSON.parse) e a retorna para ser usada pelo aplicativo.
Dessa forma, mesmo que você feche a aba e reabra o arquivo finantrack_simples.html mais tarde, todos os seus lançamentos estarão lá, garantindo que o aplicativo seja totalmente funcional e persistente.
