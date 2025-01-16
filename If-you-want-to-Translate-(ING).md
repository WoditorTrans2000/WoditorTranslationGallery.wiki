[(PT)](https://github.com/WoditorTrans2000/WoditorTranslationGallery/wiki/If-you-want-to-Translate-(ING)) | (ENG)

The aim of this wiki is to help you translate WolfRPGEditor! What tools I used to do the translation and some tips.

- Explanation of Editor.lang.dll, Editor.lang.SystemString.txt and Editor.lang.SystemValue.txt;
- Resource Hacker;
- Testing the translation;
- Some tips;

### 1.Explanation of Editor.lang.dll, Editor.lang.SystemString.txt and Editor.lang.SystemValue.txt

To get WolfRPGEditor translated, you need three things:

- Editor.Lang.dll
  > Main menu, Commands, Databases (UserDb, VarDb and SystemDb), Edit Events, icons and etc.

  > Edit using Resource hacker, unless there's another way.

- Editor.Lang.SystemString.txt 

  > Refers to SystemDb type 5. Edit using a text editor 

- Editor.Lang.SystemValue.txt

  > This refers to SystemDb type 6. Edit using a text editor 

### 2.[Resource Hacker](https://www.angusj.com/resourcehacker/)

Use it to edit Editor.Lang.dll so that it can translate. First install the program and then open it.

![Click the folder icon to open the dll](https://github.com/user-attachments/assets/2bc138eb-c694-4c51-858d-b09bbb4b8b64)
Click on the folder icon to open the dll

<br/>

![Pasta<+O+>](https://github.com/user-attachments/assets/837dff37-6406-4274-842d-99d0746fce41)
When you open the dll, several folders will appear. What matters most are the Menu, Dialog and StringTable.

<br/>

![Edite o código entre parentêses!](https://github.com/user-attachments/assets/b03cf658-4d1c-41da-a61b-c501156b6031)
When you click on the folder, a list of stars will appear. Clicking on it will bring up the code.

You just need to edit what's in quotes.

<br/>

![Janela de visualização](https://github.com/user-attachments/assets/840b9863-ec97-4a4f-9497-ea8c75128976)
A preview window will also appear, in which you can see how the WolfRPGEditor elements are looking. You can also edit in the window! (Double-click or enter)

<br/>

![Edite elemento!](https://github.com/user-attachments/assets/3d85653b-af85-4bcd-8051-bad2c61be433)
Sometimes some text gets cut off. But you can adjust the elements (button, text display, change button location) by clicking on it.

To save, click on compile(f5) and then save by clicking on the floppy disk.

<br/>

![Linguagem!](https://github.com/user-attachments/assets/dd11dcf8-4199-4b9b-8224-87c202a50f16)
You probably wanted to change the language of the resources, do this with Action > Change language for all resources. 

<br/>

![Backup!](https://github.com/user-attachments/assets/379f8373-e40b-4e10-8aa9-eb2aac6ccbf6)
Always back up your file. When you save, an original file before editing is created, this file is overwritten with each save, so be careful. 

<br/>

### 3.Testing translation

![iTeste!!!](https://github.com/user-attachments/assets/0c390d5b-3c03-44ca-93e3-bf045918f3d2)

When you want to test your translation, place the dll and the two texts in the same place as Editor.exe.

You'll know it's working when the banner says "Editor.Lang.dll mode".

### 4.Somes tips
  

   > If the translation doesn't work and the backup doesn't work either. With the original dll do action > add from a resources files, choose overwrite and make sure the language is the same. This will replace the resources with the dll you chose. This usually solves the problem (for me).

   > Resource hack has a search function, but it only searches for the resource you've selected. If you want to use another program, do action > save [Chosen resource] group to an RC file. This saves the resource in rc format, which can then be opened by a text editor or perhaps your IDE of choice.
