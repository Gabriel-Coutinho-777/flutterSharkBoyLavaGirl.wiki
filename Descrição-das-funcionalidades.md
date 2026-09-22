# Aplicativo pronto

Com o aplicativo pronto, ocorreram algumas mudanças para melhorar a interface e navegação de usuário que divergem do protótipo, porém, a estrutura básica do aplicativo foi mantida.
Nesta página, será explicado cada detalhe do aplicativo final, com capturas das telas do aplicativo em si e o código por trás dela. Primeiro, as funções que não aparece na parte de visual serão elaboradas, e posteriormente, cada conteúdo do projeto será dissecado, mostrando os respectivos widgets e linhas de código.

## Funções, classes e métodos

Esse projeto foi feito usando vários arquivos diferentes do dart e apenas um arquivo do json, que fica dentro da pasta 'assets' junto com as imagens do aplicativo.

### Main page

No começo do código, como na maioria das aplicações, estão as referências as bibliotecas que serão usadas. Isso serve para podermos usar as funções básicas do flutter, como componentes visuais, outros scripts, serviços do sistema e acesso a links externos. No caso da página principal, primeiro é referenciado o material base do flutter, e depois cada uma das páginas que se origina da main.
Após isso, é criada a função main(), responsável por iniciar a aplicação. Dentro dela, o comando runApp() executa o aplicativo e define MyApp como o widget principal que será carregado. Depois, é definida a estrutura principal do aplicativo por meio da classe MyApp. Nesse trecho, são configuradas a aparência geral da aplicação, as cores, o tema claro, a fonte utilizada, o Material Design 3 e o título exibido. Também é indicada a página inicial, representada por MyHomePage, que será apresentada ao usuário quando o aplicativo for aberto.

<img width="399" height="401" alt="image" src="https://github.com/user-attachments/assets/a738cd43-1ecd-46b1-992c-330296ca104e" />

Depois disso, é feito o conteúdo bruto da Main Page, que será mostrado posteriormente nessa página da wiki. Logo então, há algumas classes que foram utilizadas no conteudo.

Primeiro, a classe **_AssetImage**

A classe _AssetImage é um componente reutilizável criado para exibir imagens que estão armazenadas nos arquivos do aplicativo. Ela herda de StatelessWidget, pois apenas apresenta a imagem e não precisa controlar alterações internas. A classe recebe o caminho da imagem por meio de path e também permite definir opcionalmente sua altura, largura e forma de ajuste na tela. O método build() monta a imagem usando Image.asset(), aplicando essas configurações. Quando nenhum tipo de ajuste é informado, a imagem utiliza BoxFit.contain, que mantém suas proporções e faz com que ela caiba completamente no espaço disponível.

<img width="294" height="373" alt="image" src="https://github.com/user-attachments/assets/2a8bc5ca-59e1-4a62-b999-1b3e32d252b6" />


Depois, a classe **_ActionButton**

A classe _ActionButton é um botão personalizado usado para navegar entre telas do aplicativo. Ela é privada, ou seja, foi criada apenas para uso interno dentro do arquivo, e herda de StatelessWidget, porque o botão não precisa armazenar estado próprio em tempo de execução. Essa classe recebe algumas informações importantes por meio dos parâmetros do construtor: label, que é o texto exibido no botão; icon, que é o ícone; iconOnLeft, que define se o ícone fica à esquerda ou à direita do texto; e page, que é a tela para a qual o usuário será levado ao clicar. No método build(), o botão é montado com um ElevatedButton, que recebe um estilo visual com fundo azul escuro, texto branco, cantos arredondados e tamanho mínimo grande para facilitar o toque em celular. Em seguida, é criada uma Row para organizar o ícone e o texto no interior do botão, respeitando a ordem escolhida por iconOnLeft. Quando o usuário toca no botão, o código usa Navigator.of(context).push() para abrir uma nova página, passando MaterialPageRoute com a tela definida em page. Esse mecanismo é o padrão do Flutter para navegação entre telas, então essa classe funciona como um atalho visual para levar o usuário para outra seção do app.

<img width="486" height="826" alt="image" src="https://github.com/user-attachments/assets/4264dcc0-f4d1-44f5-a1e8-3e07f399a3ad" />

### AppBar

O aplicativo utiliza um sistema de universalização da AppBar, widget que fica no topo da tela e geralmente tem função de navegação. Foi criado um script a parte com uma AppBar padrão que será utilizada em toda as páginas. Isso evita redundância e organiza melhor a programação.

Dentro do AppBar, há um botão à esquerda, leading, com um ícone de casa. Esse botão, ao ser pressionado, usa Navigator.of(context).pop() para voltar à tela anterior. Em outras palavras, ele funciona como um botão de “voltar ao início” dentro da navegação do app. No centro da barra,uma imagem é carregada com largura e altura específicas. Isso significa que em vez de usar texto, o app exibe um logo visual na parte superior. O centerTitle: true garante que essa imagem fique centralizada na barra.

<img width="351" height="361" alt="image" src="https://github.com/user-attachments/assets/52cb05ab-c4ae-4fe1-9150-ad4f48cbdca0" />

<img width="493" height="65" alt="image" src="https://github.com/user-attachments/assets/def07017-a13f-486b-96ba-de829e283c8c" />


### Outras páginas

Tendo em vista que as outras páginas tem poucas classes próprias, cada uma delas será explicada posteriormente quando fomos falar do conteúdo bruto do aplicativo. Essas páginas são as que o usuário é direcionado quando clica em algum dos botões do main. Também é bom notar que são essas as páginas que usam o JSON.


## Conteúdo

### Main Page

A página inicial do app começa com a AppBar já mencionada posteriormente, com botão de navegação para a página inicial (IconButton), depois, dentro de uma visualização de scroll de herança única, segue-se uma imagem  de Sharkboy e Lavagirl com o título do filme em baixo (um Text dentro de um Container)

<img width="387" height="665" alt="image" src="https://github.com/user-attachments/assets/2f4313fb-8aaa-4cc9-8689-fcbda0f5675b" />
<img width="501" height="509" alt="image" src="https://github.com/user-attachments/assets/b19fa463-3717-4533-bffc-282e37d9339e" />


Após isso, alguns textos dentro de preenchimentos (Padding) são colocados, como um titulo, um resumo do aplicativo e um sinalizador. Cada um tem tamanho e formatação diferente

<img width="329" height="505" alt="image" src="https://github.com/user-attachments/assets/dfc85a0a-6333-41fd-b3ac-bf4c51d18e48" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/d5884ebc-f2e9-43c8-8be9-446607597361" />


Depois, foram colocados os botões de acesso para as outras páginas usando a função **_ActionButton**, cada um deles leva a um lugar diferente e usam um ícone respectivo, e no final, um pequeno texto com os créditos do app, dando fim ao conteúdo da página main.

<img width="506" height="783" alt="image" src="https://github.com/user-attachments/assets/2e05adfc-0b02-47d4-bd7b-52ab86576ba1" />
<img width="500" height="549" alt="image" src="https://github.com/user-attachments/assets/c1050a25-37f2-4aa9-ab6d-ad422b350647" />


### Enredo, livro e origem

As páginas de enredo, livro e origem seguem o mesmo padrão simples entre si. Elas primeiro referenciam o JSON e o script do AppBar e já começam seu conteudo. Primeiro, uma imagem retirada do JSON logo abaixo do AppBar, depois um texto explicando cada tema. A única exceção é a página do livro, que ao invés de sua imagem ser alinhada com o canto da tela, é apenas uma foto da capa do livro original com as bordas arredondadas sem encostar em nenhuma parede do app.

<img width="278" height="347" alt="image" src="https://github.com/user-attachments/assets/20918401-3f7c-4975-bf95-ae19d2e77814" />
<img width="498" height="723" alt="image" src="https://github.com/user-attachments/assets/8ae66e61-d07d-435b-9e11-1015fde6b47a" />
<img width="499" height="808" alt="image" src="https://github.com/user-attachments/assets/3cd4cbea-61d2-46ac-9005-787e0665f184" />
<img width="499" height="824" alt="image" src="https://github.com/user-attachments/assets/157f9d5a-3de3-439f-b358-78648820fa46" />


### Personagens

Na página dos personagens, inicialmente, ocorre o mesmo padrão das outras, porém depois do texto, é feito um carrossel apresentando os personagens que foram colocados em uma lista no JSON, com cada objeto tendo uma imagem ícone, um nome, uma brevíssima descrição e um link externo para a wiki do personagem no fandom.
<img width="499" height="895" alt="image" src="https://github.com/user-attachments/assets/50688db1-7cec-47f2-a11a-35595ae3dd6e" />
<img width="613" height="691" alt="image" src="https://github.com/user-attachments/assets/d726fb10-775d-4a09-892d-de89c5757075" />


### Dados técnicos

A página de dados técnicos foge do padrão das outras. Ela não tem imagem nem texto corrido, ela usa uma lista do JSON para colocar dados técnicos rápidos e singulares um seguido do outro, com cada um deles tendo um ícone, nome e texto pequeno.

<img width="366" height="822" alt="image" src="https://github.com/user-attachments/assets/17f3793a-ba62-49fd-adf8-c6647293a4bf" />
<img width="495" height="936" alt="image" src="https://github.com/user-attachments/assets/540c395b-2ce6-42e9-b16b-61a9a5293624" />


Ao invés de referenciar diversas vezes cada ícone em cada container, foi criada antes uma função em seu script que já dita que ícone será usado de acordo com o JSON
<img width="310" height="276" alt="image" src="https://github.com/user-attachments/assets/3c35f4df-6778-49b0-bab3-1c4619aa9dbe" />