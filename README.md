# filmes-poo

Projeto simples para praticar:

O Projeto: Gerenciador de Filmes
O objetivo é construir um console app simples que permita ao usuário gerenciar uma lista de filmes. Usaremos conceitos de POO para modelar um filme e classes para organizar a lógica do CRUD.

Sua Tarefa:
Criação da Classe Filme (POO):

Crie uma classe Filme.

Ela deve ter as seguintes propriedades:

Id (tipo int, com set privado para garantir que seja único, mas com get público).

Titulo (tipo string).

AnoLancamento (tipo int).

Crie um construtor que receba Titulo e AnoLancamento como parâmetros.

Criação da Classe FilmeService (CRUD):

Crie uma classe FilmeService. O papel dela é ser o "cérebro" da aplicação, lidando com a lógica de negócio e os dados.

Dentro dela, declare uma lista estática privada de filmes: private static List<Filme> \_filmes = new List<Filme>();.

Crie um contador estático para gerar o Id automaticamente: private static int \_proximoId = 1;.

Implemente os seguintes métodos públicos para o CRUD:

AdicionarFilme(Filme novoFilme): Adiciona um filme à lista. Antes de adicionar, atribua a ele o valor de \_proximoId e, em seguida, incremente o contador.

ListarFilmes(): Retorna a lista completa de filmes. Se a lista estiver vazia, retorne uma mensagem indicando isso.

BuscarFilmePorId(int id): Retorna um objeto Filme se ele for encontrado pelo Id, ou null caso contrário.

AtualizarFilme(int id, string novoTitulo, int novoAno): Busca o filme pelo Id e, se encontrado, atualiza seu Titulo e AnoLancamento. Retorne true em caso de sucesso e false em caso de falha (filme não encontrado).

ExcluirFilme(int id): Busca o filme pelo Id e o remove da lista. Retorne true em caso de sucesso e false em caso de falha.

Implementação no Program.cs:

No método Main, crie um loop while para manter a aplicação em execução.

Dentro do loop, mostre um menu de opções para o usuário, como: "1. Adicionar", "2. Listar", "3. Buscar", "4. Atualizar", "5. Excluir", "0. Sair".

Use um switch ou if/else if para chamar os métodos apropriados da sua classe FilmeService com base na escolha do usuário.

É importante que a interface do usuário seja amigável. Por exemplo, ao adicionar um filme, peça o título e o ano. Ao atualizar, peça o ID do filme a ser atualizado, além do novo título e ano.

Dica: A classe FilmeService não precisa ser estática, mas para este mini-projeto, a abordagem estática simplifica a chamada dos métodos diretamente do Program.cs, sem a necessidade de instanciar a classe.
