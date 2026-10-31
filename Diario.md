# Data: 10/10/2026

## O que foi feito

- Criação do repositório no GitHub + estruturação básica das pastas e arquivos.

## Próximo passo

- Definição do tema, entidades e relacionamentos.

## Dificuldades encontradas

- Não houve dificuldade.

## Como resolvi

- Não precisei resolver pois não houve dificuldade.



# Data 11/10/2026

## O que foi feito

- Criação da Branch Models para tabelas e banco de dados.
- Criação das entidades do projeto junto de seus relacionamentos.
- Construção das tabelas referentes ao banco de dados.
- Atualização do diário.
- Realização dos requisitos da entrega parcial do dia 13/10/2026.

## Próximo passo

- Criação das camadas C e V do MCV -- Controlers -- e -- Views -- Contendo as funções e operações de cada entidade além dos arquivos HTML e CSS para visualização das operações e entidades funcionais do projeto.

## Dificuldades encontradas

- Criação da tabela entermediaria entre as entidades receita e produto e problemas de importação entre o database.py e entidades.py

## Como resolvi

- Pesquisei sobre meus problemas no google e fui ao site abaixo:

### [https://pt.stackoverflow.com/questions/239413/flask-relacionamento-de-tabelas-sqlalchemy](https://pt.stackoverflow.com/questions/239413/flask-relacionamento-de-tabelas-sqlalchemy)



# Data 14/10/2026

## O que foi feito

- Proteção das colunas no Models com "nullable = False.

## Próximo passo

- Criação das camadas C e V do MCV -- Controlers -- e -- Views -- Contendo as funções e operações de cada entidade além dos arquivos HTML e CSS para visualização das operações e entidades funcionais do projeto.

## Dificuldades encontradas

- Não houve dificuldade.

## Como resolvi

- Não precisei resolver pois não houve dificuldade.



# Data 15/10/2026

## O que foi feito

- Criação da entidade Compra e compra_produto além de separação da criação da classe Base para o arquivo database.py.
- Criação da pasta blueprints para organização dos blueprints do projeto.
- Configurações iniciais no app.py.

## Próximo passo

- Criação das camadas C e V do MCV -- Controlers -- e -- Views -- Contendo as funções e operações de cada entidade além dos arquivos HTML e CSS para visualização das operações e entidades funcionais do projeto.

## Dificuldades encontradas

Não houve dificuldade.

## Como resolvi

Não precisei resolver, pois não houve dificuldade.

# Data 16/10/2026

## O que foi feito
- Criação dos métodos do usuario em models - Criação, atualização, delete e receber o id da sessão.
- Criação das rotas do Auth: login, logout e cadastro.
- Criação da pasta services para centralização dos métodos que necessitam de conexão com o banco e lógica de negócio.
- Criação das pastas dos templates para os devidos Blueprints bem como suas inicializações e importações nos routes.py.
- Criação dos services do blueprint produto e controllers dos produtos.
- Criação da lógica do preenchimento do banco de dados em seed.py.
- Criação da coluna categoria na entidade produtos para buscar os produtos pela categoria.
- Correções nas rotas e linkagens nos blueprints Auth e produto.

## Próximo passo
- Criação do restante das rotas que envolvem a entidade do Usuario, Carrinho e Compra.
- Criar e terminar a Camada View (Templates).
- Ligar as camadas do MVC para visualização inicial das funcionalidades do projeto.

## Dificuldades encontradas

Não houve dificuldade.

## Como resolvi

- Não precisei resolver, pois não houve dificuldade.


# Data: 17/10/2026
## O que foi feito: 
- Começo das rotas do carrinho, inicio do html para testar futuramente com aplicações no backend e criação dos services do carrinho.

- Criação dos templates para a página inicial ( index ) bem como para o arquivo base , arquivo adicional para rotatividade e controle dos comentários na página inicial e templates para a loja e os produtos específicos.

- Corrige erros de lógica em seed.py, como adição da importação do método que cria o banco.

- Criação de 2 novos métodos dentro do service do produto, buscando produtos no historico de compras e a listagem dos comentários sobre os produtos.

- Corrige declaração das rotas do blueprint Auth e a prepara para futuras interações entre os templates index, login  e cadastro.

- Importa as rotas dentro do __init__.py dentro de cada blueprint para evitar possíveis erros ao executar o código.

- Adiciona uma coluna na entidade carrinho que, por um erro, havia sido removida.

- Cria pasta Static com outra pasta css para arquivos de estilização das páginas html e futuras melhorias quando ao uso de imagens para os produtos sem precisar de uma base padrão.

- Importação e registra todos os blueprints previamente no app.py para evitar erros, além da criação da rota que toma conta da página inicial, index.

- Criação dos templates e estilização relacionados ao usuário: editar_usuario, excluir_usuario, login, cadastro, etc

- Criação das rotas de excluir o usuário e editá-lo.
## Próximo passo: 
- Criar o restante dos Views e Controllers necessários, além de integrar as diferentes páginas com seus respectivos backends.
## Dificuldades encontradas: 
- esqueci como usar o select(._.).
- Divergências na nomenclatura de algumas rotas nos blueprints. Essas divergências aconteciam no jinja, como por exemplo `url_for('user.perfil')` era o certo, mas lá estava `url_for('usuario.perfil')`.

## Como resolvi:
fui na documentação do sqlalchemy.

### https://docs.sqlalchemy.org/en/20/orm/queryguide/select.html

- Renomeando as rotas nos blueprints e nos url_for() dos templates, nada difícil.


# Data: 22/10/2026

## O que foi feito

- Criação dos services do carrinho
- implementação da lógica funcional da adição dos produtos ao carrinho, Controler e Model sem o View.
- Revisão da camada View na página do usuário, ajuste no nome.
- Adição de um produto novo e uma nova categoria de produtos no seed.py.

## Próximo passo

- Finalização dos serviços do carrinho + integração com View estilizado.
- Construção das camadas C e V para a entidade compras junto de verificações de segurança com login.
- Criação das imagens para cada produto.

## Dificuldades encontradas

- Integração dos produtos no carrinho.

## Como resolvi

- Consultando códigos do professor prévios, especificamente o código sobre o cadastro de livros.

# Data: 23/10/2026

## O que foi feito

- rota e service de remoção do produto do carrinho.

## Próximo passo

- ordernar o carrinho por ordem de pedido.

## Dificuldades encontradas

- Não houve dificuldade.

## Como resolvi

- so mudei a logica de adicionar para remover.


# Data: 24/10/2026

## O que foi feito

- Criação da entidade Comentário junto dos relacionamentos 1:N entre usuário e produto, em vez de ser uma lista criada direta no index.html.
- Criação dos services da entidade Comentário para listagem dos comentarios.
- Alteração do nome e descrição de 1 produto.
- População do banco de dados com os comentários em seed.py. 

## Próximo passo

- Finalizar os serviços do carrinho e começar a produzir os controllers da entidade compra.

## Dificuldades encontradas

- Criar o método da listagem dos comentários devido ao erro DetachedInstanceError, ligado ao tempo de abertura e fechamento das conexões entre a sessão com as entidades produto e comentário.

- Erro ao tentar encontrar comentários, sugestões e os produtos quando abria em um navegador nunca usado antes. A página inicial não rodava.

- Erro em usar o add.all na lista dos comentários.

## Como resolvi

- Pesquisei nos seguintes sites abaixo em busca de uma forma para alterar a consulta e cheguei em um método chamado .options e um joinedLoad.
### https://zappytalks.medium.com/understanding-the-error-detachedinstanceerror-in-sqlalchemy-53ef13eecfa0
### https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html

- Tirei a declaração da variavel comentarios do if em app.py que verifica se tem um id do usuario na sessão.

- Usei um for para dar add em cada coluna enquanto existisse algum valor na lista.

# Data: 26/10/2026

## O que foi feito

- rotas e services das compras.

## Próximo passo

- colocar a descrição das compras como sendo a informação do produto e juntar o view com o blueprint.

## Dificuldades encontradas

- houve certa dificuldade para manipular a tabela de produtos_compra.

## Como resolvi

- so mudei a logica do carrinho e adaptei pras compras.



# Data: 27/10/2026

## O que foi feito

- adiciona o html de carrinho em view.

## Próximo passo

- adaptar compra e carrinho para usar quantidade.

## Dificuldades encontradas

- não houve dificuldade.

## Como resolvi

- gpt que fez o html, só fiz comitar.


# Data: 27/10/2026

## O que foi feito

- Implementação dos serviços para as imagens dos produtos.
- Implementação das imagens dos produtos com a integração das camadas View, Model e Controllers.
- Correção da ordem de aparecimento das categorias na página da loja.
- Implementação do jinja para aparecimento e validação das imagens.
- Alteração forçada do css para comportar todas as imagens.
- Verificação e proteção do acesso às rotas do produto e detalhes dos produtos nos controllers dos produtos

## Próximo passo

- Implementar a Camada controller junto da View das entidades compras e carrinho

## Dificuldades encontradas

- Definição de aparecimento das imagens de forma flexível sem uso da url fixa.
- Integração entre múltiplas camadas do MVC.
- Escolhas de estilização das imagens para comportar a aparição delas na home e na loja.
- Definição de aparecimento das imagens com o jinja no macros.html.
- ### Definição da rota das imagens no service das imagens dos produtos.
- Escolha de funções para encontrar as imagens certas.
- Criação da rota do template global no app.py.

## Como resolvi

- Criando uma lista manual dos produtos relacionando os nomes dos produtos presentes no database.py com nomes dos arquivos das imagens selecionados manualmente.
- Utilizando recursos do jinja de refinições das variaveis e de condicionais relacionando a função imagem_produto_url do app.py que recebe a função que busca a imagem no service da imagem do produto.
- Forçar a mudança de proporção das imagens, mesmo que nem todas caibam no fundo, além de tentar mascarar algumas imagens com fundos únicos.
- Usando a documentação do python para descobrir a definição do caminho dos arquivos com .parent e .resolve, além de indicar o que cada .parent e __file__ é.
https://docs.python.org/pt-br/3/library/pathlib.html
- Uso do método is_file para verificar se o arquivo existe em tal diretório ou caminho pelo site do python.
https://docs.python.org/pt-br/3/library/pathlib.html
- Tentativas e erros criando e colocando a função presente no service imagens_produtos em vários arquivos diferentes, até testar a possibilidade de fazer essa consulta da imagens nas rotas globais base do projeto, ou seja, ao lado do index. E chamando a função do app.py em vez de chamar diretamente a função imagem_do_produto no service.


# Data: 28/10/2026

## O que foi feito

- corrige rota/compra_adicionar para ser usada no template que também foi corrigido.
- adiciona proteção rotas/compra e carrinho.
- corrige o service/compra com alguns problemas para a dev atual e a lógica utilizada.
- adiciona column quantidade em carrinho_produto.
- ajusta e adiciona no service/carrinho p/ usar quantidade.
- corrige rota/compra e carrinho na parte de redirecionar p/ login, e adiciona rota/carrinho_retirar.
- adapta e testa sem finalizar o template/carrinho p/ usar quantidade.

## Próximo passo

- continuar a correção em compras para usar quantidade.

## Dificuldades encontradas

- houve certa dificuldade no service para utilizar quantidade.

## Como resolvi

- continuei olhando a documentação do select.



# Data: 28/10/2026

## O que foi feito

- Correção da integração da compra e do carrinho na dev, incluindo rotas, serivces e template.
- Correção do aparecimento das imagens dos produtos nos templates de compras e carrinho.
- Correção dos links de direcionamento ao perfil do usuario em compras e na home.

## Próximo passo

- Corrigir alguns erros relacionados a lógica(Compras repetidas e iguais para todos os usuários, lista de compras que não absorve novos produtos colocados em outros carrinhos).

## Dificuldades encontradas

- Houve uma certa complexidade para entender o que estava escrito no html e no service.
- Usar o jinja para o aparecimento das imagens.

## Como resolvi

- Observando e testando resolvi o problema no html e no service foi mais complicado, o codigo anteriormente feito foi para um estilo totalmente diferente, por issoc tive que corrigir a forma como as compras eram listadas.
- Mudando estilos do css quanto as imagens.



# Data: 29/10/2026

## O que foi feito

- adapta service/compra p/ quantidade.
- adiciona column quantidade em compra_produto e em rota/compra.
- adapta o template para usar quantidade.

## Próximo passo

- correção do erro de lógica em descrição de compras(o que estaria escrito).

## Dificuldades encontradas

- não houve dificuldade.

## Como resolvi

- foi mais de boa, olhei o que fiz antes e deu tudo certo.



# Data: 29/10/2026

## O que foi feito

- Atualização mínima e sutil no css do carrinho.

## Próximo passo

- Corrigir alguns erros relacionados a lógica(Compras repetidas e iguais para todos os usuários, lista de compras que não absorve novos produtos colocados em outros carrinhos).
- Corrigir erro de exibição do usuário após ter efetuado uma compra.

## Dificuldades encontradas

- Não houve dificuldade.

## Como resolvi

- Não precisei resolver pois não houve dificuldade.



# Data: 30/10/2026

## O que foi feito

- Correção de um bug quando o usuário acessava seu perfil após realizar uma compra.
- Adição de um link na página do usuário para visualizar a página de compras dele.
- Correção a descrição das compras.
- Correção da rota para perfil.
- Correção de um bug ao deletar o usuário que já fez uma compra e tentar logar com outro usuário.

## Próximo passo

- Corrigir qualquer erro encontrado.
- Finalizar o readme com as funções dos membros restantes.

## Dificuldades encontradas

- Fazer o contador da quantidade dos produtos no perfil do usuário.
- Encontrar o local do erro do usuário após efetuar uma compra.
- Localizar o erro do delete do usuário.

## Como resolvi

- Usando o selectinload no get_usuario para alterar a lógica de exibição dos usuários.
- Pesquisando um contador no google para poder usar no html e achei o loop.index para o contador de compras.
- Usando o cascade = "all, delete-orphan" na classe Usuario coluna carrinho.



# Data: 31/10/2026

## O que foi feito

- corrige service/produto para usar quantidade.
- corrige template/perfil para usar quantidade.
- Corrige o delete do usuário, que antes deletava apenas o usuário, agora deleta tudo que for relacionado a ele junto a ele para evitar quaisquer erros de reaproveitamento.
- Cria uma verificação adicional nos routes do user_bp para evitar que seja possível acessar perfis de outros usuários estando deslogado pela página inicial.
- Cria função para verificar se o id do usuário está presente na sessão, caso contrário, a sessão será limpa e o usuario fica deslogado.
- Adiciona argumento específico para as tabelas Usuario, Compra e Carrinho em models para evitar reaproveitamento dos ids de outros usuários já existentes junto de cascade no Usuario para não permitir heranças entre futuros usuários.
- Altera a maneira que os produtos comprados são exibidos para que produtos já comprados não reapareçam no card, sendo incluidos na variavel vistos.

## Próximo passo

- Aguardar a avaliação do docente.

## Dificuldades encontradas

- Troca da lógica do delete do usuário.
- Uso e onde colocar o cascade e do __table_args__ = {'sqlite_autoincrement': True}
- Reformulação do código dos produtos comprados no jinja.

## Como resolvi

- Usando o que já foi feito anteriormente.
- Forçando o delete de tudo que existe relacionado ao usuário, e não somente ele.
- Buscando informações sobre heranças e uso repetido nos links abaixo
https://www.sqlitetutorial.net/sqlite-autoincrement/
https://docs.sqlalchemy.org/en/21/orm/cascades.html
- Envolvendo uma lógica de verificação de itens dentro de um dicionário, caso algo já esteja no card do produto, esse algo será enviado a lista de vistos, caso contrário, vai para o card.