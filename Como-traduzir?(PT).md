Introdução (PT) | (ENG)

O objetivo desse wiki é ajudar você na tradução do WolfRPGEditor!
Quais ferramentas eu usei para fazer a tradução e algumas dicas.

* 1. [Explicação do Editor.lang.dll, Editor.lang.SystemString.txt e Editor.lang.SystemValue.txt;](https://github.com/WoditorTrans2000/WoditorTranslationGallery/wiki/Como-traduzir%3F%28PT%29/_edit#1explica%C3%A7%C3%A3o-do-editorlangdll-editorlangsystemstringtxt-e-editorlangsystemvaluetxt)

* 2. [Resource Hacker;](https://github.com/WoditorTrans2000/WoditorTranslationGallery/wiki/Como-traduzir%3F%28PT%29/_edit#2resource-hacker)

* 3. [Testando a tradução;](https://github.com/WoditorTrans2000/WoditorTranslationGallery/wiki/Como-traduzir%3F%28PT%29/_edit#3testando-tradu%C3%A7%C3%A3o)

* 4. [Algumas dicas;](https://github.com/WoditorTrans2000/WoditorTranslationGallery/wiki/Como-traduzir%3F%28PT%29/_edit#4algumas-dicas)

### 1.Explicação do Editor.lang.dll, Editor.lang.SystemString.txt e Editor.lang.SystemValue.txt

Para ter o WolfRPGEditor traduzido, você precisa de três coisas:

- Editor.Lang.dll

  > Menu principal, Comandos, Databases(UserDb, VarDb e SystemDb), Editar Eventos, ícones e etc.

  > Edite usando Resource hacker, a não ser que tenha outro jeito.

- Editor.Lang.SystemString.txt 

  > Se refere ao SystemDb tipo 5. Edite usando um editor de texto 

- Editor.Lang.SystemValue.txt

  > Se refere ao SystemDb tipo 6. Edite usando um editor de texto 

### 2.[Resource Hacker](https://www.angusj.com/resourcehacker/)

Use para editar o EditorLang.dll, para que assim possa traduzir. Primeiro instale o programa e depois abra ele.

![Clique no ícone de pasta para abrir o dll](https://github.com/user-attachments/assets/2bc138eb-c694-4c51-858d-b09bbb4b8b64)
Clique no ícone de pasta para abrir o dll

<br/>

![Pasta<+O+>](https://github.com/user-attachments/assets/837dff37-6406-4274-842d-99d0746fce41)
Quando abrir o dll, aparecerá várias pastas. O que mais importa são o Menu, Dialog e StringTable.

<br/>

![Edite o código entre parentêses!](https://github.com/user-attachments/assets/b03cf658-4d1c-41da-a61b-c501156b6031)
Quando clicar na pasta, irá aparecer uma lista de estrela. Clicando nela vai aparecer o código.

Você precisa apenas editar o que estão em entre aspas.

<br/>

![Janela de visualização](https://github.com/user-attachments/assets/840b9863-ec97-4a4f-9497-ea8c75128976)
Também aparecerá uma janela de visualização, nele pode ver como os elementos do WolfRPGEditor estão ficando. Você também pode editar na janela! (Clique-duplo ou enter)

<br/>

![Edite elemento!](https://github.com/user-attachments/assets/3d85653b-af85-4bcd-8051-bad2c61be433)

Algumas vezes alguns texto ficam cortado. Mas você pode ajustar os elementos (Botão, visualização do texto, mudar o local do botão) clicando nela.

Para salvar clique em compilar(f5) e depois salve clicando no disquete.

<br/>

![Linguagem!](https://github.com/user-attachments/assets/dd11dcf8-4199-4b9b-8224-87c202a50f16)
Você provavelmente queria mudar a linguagem dos recursos, faça isso com Action > Change language for all resource. 

<br/>

![Backup!](https://github.com/user-attachments/assets/379f8373-e40b-4e10-8aa9-eb2aac6ccbf6)
Sempre backup seu arquivo. Quando você salva, um arquivo original antes da edição é criado, esse arquivo é substituído a cada salvamento, então tenha cuidado. 

<br/>


### 3.Testando tradução

![iTeste!!!](https://github.com/user-attachments/assets/0c390d5b-3c03-44ca-93e3-bf045918f3d2)

Quando querer testar sua tradução, coloque o dll e o dois textos, no mesmo local do Editor.exe.

Você saberá que está funcionando quando banner dizer "Editor.Lang.dll mode".

### 4.Algumas dicas
  

   > Se a tradução não funcionar e o backup também não. Com o dll original faça action > add from a resources files, escolha overwrite e tenha certeza que a linguagem é o mesmo. Isso vai substitui os recursos com o dll que você escolheu. Normalmente isso resolve o problema. (Pra mim)

   > Resource hack tem uma função de procurar, mas apenas procura o recurso que selecionou. Se quer usar outro programa, faça action > save [Recurso escolhido] group to an RC file. Isso salva o recurso no formato de rc, que então pode ser aberto por um editor de texto ou talvez sua IDE de preferência.
