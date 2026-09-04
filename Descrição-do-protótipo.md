## TELA INICIAL
Na nossa tela inicial, teremos um grande papel de fundo mostrando os deuteragonistas da série, sendo eles o Sharkboy e a Lavagirl.
Embaixo, um resumo breve da série pra trazer contexto pra quem estiver vendo ou revendo e for se aprofundar mais no site.
Logo abaixo do Resumo temos multiplas opções de Widgets que irão levar o usuario para diferentes páginas do nosso aplicativo, sendo elas:
O enredo, os personagens, a origem do filme, o livro que inspirou e os dados técnicos.

Widgets a serem utilizados:

Scaffold <br>
AppBarSingleChildScrollView <br>
Column <br>
Stack <br>
Image <br>
Text <br>
Padding <br>
Container <br>
Card <br>
InkWell ou GestureDetector <br>

**CAPTURA:**<br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075634" src="https://github.com/user-attachments/assets/3f39e6b4-b5e6-4d25-af7b-6d96cf5731a3" />

## ENREDO
A pagina relacionada ao enredo ira trazer a narrativa que compõe a obra, juntando os acontecimentos, desenvolvimentos da história e dos personagens e imagens para mostrar a construção do mundo e a estética geral da série.
A imagem abaixo é um exemplo, trazendo um resumo do inicio da história que abre com o protagonista, chamado Max, e com os eventos que desencadeiam oque acontece a seguir.

Widgets utilizados:
Scaffold <br> 
AppBar <br>
SingleChildScrollView <br>
Column <br>
Text — para os textos da narrativa. <br>
Image — para as imagens relacionadas aos acontecimentos. <br>

**CAPTURA:**<br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075654" src="https://github.com/user-attachments/assets/232f8c50-4211-4afe-9d04-adb881fd7fb5" />

## PERSONAGENS
Na página de personagens, iremos trazer de maneira resumida o papel de cada um dos personagens do filme. Incluindo a relação deles com o protagonista, onde eles se posicionam e como eles afeta a narrativa e o desfecho de cada um deles. Eles foram escolhidos entres os principais personagens que aparecem, sendo eles o Max, o Sharkboy, a Lavagirl, o Senhor Elétrico, o Minus, a Princesa de Gelo. (Sujeito a mudanças)

Widgets a serem utilizados:
Scaffold <br> 
AppBar <br>
SingleChildScrollView <br>
Column <br>
Text — para os textos da narrativa. <br>
Image — para as imagens relacionadas aos acontecimentos. <br>

**CAPTURA:**<br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075704" src="https://github.com/user-attachments/assets/c8f2adc4-0026-4997-bde0-39c215dde562" />

## ORIGEM
Na parte de origem, iremos nos aprofundar mais na produção do filme e como ele surgiu. Iremos trazer um pouco da influência da familia Rodriguez na criação da história e algumas curiosidades relacionadas a produção como um todo.

Widgets a serem utilizados:
Scaffold <br> 
AppBar <br>
SingleChildScrollView <br>
Column <br>
Text<br>
Image <br>

**CAPTURA:**<br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075712" src="https://github.com/user-attachments/assets/6f691691-bec3-44ba-aaa3-00fcfffd4282" />

Além da origem, também decidimos trazer um pouco do livro que originou a história principal, a HQ de Sharkboy e Lavagirl original feito pelo filho do diretor Robert Rodriguez, o Racer Max Rodriguez.

Widgets a serem utilizados:
Scaffold <br> 
AppBar <br>
SingleChildScrollView <br>
Column <br>
Text<br>
Image<br>

**CAPTURA:** <br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075723" src="https://github.com/user-attachments/assets/c0d0dd47-d30c-404f-bc7b-110a4e440a41" />

## DADOS TÉCNICOS
Por fim, em respeito aos produtores e para o conhecimento geral dos usuarios, iremos trazer os dados técnicos relacionados ao filme.
Nessa página de dados técnicos estarão informações sobre a bilheteria, atores, produtores, produção e pós lançamento do filme.

Widgets a serem utilizados:
Scaffold <br> 
AppBar <br>
SingleChildScrollView <br>
Column <br>
Text<br>
Image <br>

**CAPTURA:** <br>
<img width="168" height="334.5" alt="Captura de tela 2026-09-03 075734" src="https://github.com/user-attachments/assets/06d43693-e430-43a1-8800-8de240fa6cee" />

### COMO FUNCIONA?

Essa aplicação em Flutter consegue funcionar sem problemas utilizando apenas os widgets básicos fornecidos pelo flutter.
o **Scaffold** ira servir para definir a estrutura das páginas.
O **Appbar** vai servir para definir o titulo.
Para a rolagem, iremos usar o **SingleChildScrollView**, que permite que a tela role pra cima e para baixo.
o **Collumn** organiza os elementos da tela.
**Image** exibe imagens que podem ser modificadas em tamanho.
E usando **Inkwell** nós conseguimos criar botões que podem ser tocados para a troca de página a página que sera o detalhe principal do projeto.

### MÉTODOS E ATRIBUTOS
Nessa parte a gente define resumidamente como cada Método e Atributo vai ser usado para alterar a estrutura dos widgets e do aplicativo
no geral, no ínicio:<br>
"app bar" e "body" serão usados com o Widget (classe Scaffold) para definir a estrutura básica de cada tela<br>
com o Appbar: "title" "background color", "leading" e "actions" definem caracteristicas básicas do titulo. <br>
em Column, usaremos: children, mainAxisAlignment e crossAxisAligmet para organizar os textos nas colunas. <br>
em Image: Image, width, height, fit serve para configurar a exibição da imagem.<br>
data, style, textAlign, maxLines são atributos que servem para manipular textos. <br>
com GestureDetector, onTap, child e BorderRadius definem como ele vai funcionar e configuram o widget que ira
servir para troca de páginas.

