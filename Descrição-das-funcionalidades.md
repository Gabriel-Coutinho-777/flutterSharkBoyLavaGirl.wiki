Com o aplicativo pronto, ocorreram algumas mudanças para melhorar a interface e navegação de usuário que divergem do protótipo, porém, a estrutura básica do aplicativo foi mantida.
Nesta página, será explicado cada detalhe do aplicativo final, com capturas das telas do aplicativo em si e o código por trás dela. Primeiro, as funções que não aparece na parte de visual serão elaboradas, e posteriormente, cada conteúdo do projeto será dissecado, mostrando os respectivos widgets e linhas de código.

# Funções, classes e métodos

Esse projeto foi feito usando vários arquivos diferentes do dart e apenas um arquivo do json, que fica dentro da pasta 'assets' junto com as imagens do aplicativo.

### Main page

No começo do código, como na maioria das aplicações, estão as referências as bibliotecas que serão usadas. Isso serve para podermos usar as funções básicas do flutter, como componentes visuais, outros scripts, serviços do sistema e acesso a links externos. No caso da página principal, primeiro é referenciado o material base do flutter, e depois cada uma das páginas que se origina da main.
Após isso, é criada a função main(), responsável por iniciar a aplicação. Dentro dela, o comando runApp() executa o aplicativo e define MyApp como o widget principal que será carregado. Depois, é definida a estrutura principal do aplicativo por meio da classe MyApp. Nesse trecho, são configuradas a aparência geral da aplicação, as cores, o tema claro, a fonte utilizada, o Material Design 3 e o título exibido. Também é indicada a página inicial, representada por MyHomePage, que será apresentada ao usuário quando o aplicativo for aberto.

<img width="399" height="401" alt="image" src="https://github.com/user-attachments/assets/a738cd43-1ecd-46b1-992c-330296ca104e" />

Depois disso, é feito o conteúdo bruto da Main Page, que será mostrado posteriormente nessa página da wiki. Logo então, há algumas classes que foram utilizadas no conteudo.

Primeiro, a classe **_AssetImage**

A classe _AssetImage é um componente reutilizável criado para exibir imagens que estão armazenadas nos arquivos do aplicativo. Ela herda de StatelessWidget, pois apenas apresenta a imagem e não precisa controlar alterações internas. A classe recebe o caminho da imagem por meio de path e também permite definir opcionalmente sua altura, largura e forma de ajuste na tela. O método build() monta a imagem usando Image.asset(), aplicando essas configurações. Quando nenhum tipo de ajuste é informado, a imagem utiliza BoxFit.contain, que mantém suas proporções e faz com que ela caiba completamente no espaço disponível.

<img width="294" height="373" alt="image" src="https://github.com/user-attachments/assets/2a8bc5ca-59e1-4a62-b999-1b3e32d252b6" />

