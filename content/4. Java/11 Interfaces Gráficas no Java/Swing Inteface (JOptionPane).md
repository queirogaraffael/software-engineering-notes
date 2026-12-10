- `JOptionPane` é uma classe da biblioteca Java Swing que permite a exibição de caixas de diálogo para interação com o usuário em aplicativos de desktop Java.
## **Métodos**
|   |   |
|---|---|
|showConfirmDialog|Solicita uma confirmação como(YES, NO, CANCEL)|
|showInputDialog|Solicita algum valor|
|showMessageDialog|Informa ao usuário sobre algo|
|showOptionDialog|Unificação dos tres acima|
## Parametros
|   |   |
|---|---|
|parentComponent|Define a caixa de diálogo onde irá aparece todo o conteúdo. Há duas  <br>maneiras de definir a caixa de diálogo a primeira você mesmo cria  <br>utilizando os conceitos da classe JFrame. A segunda, você define esse  <br>parametro como null e o java irá gerar uma caixa de diálogo padrão.|
|message|É a messagem que o usuário deve ler. Esta mensagem pode ser uma simples String ou um conjunto de objetos.|
|messageType|Define o estilo da mensagem. O gerente de aparencia pode expor a  <br>caixa de dialogo de formas diferentes,dependendo deste valor, pode  <br>fornecer um icone padrão.Exemplos:  <br>• ERROR_MESSAGE  <br>• INFORMATION_MESSAGE  <br>• WARNING_MESSAGE  <br>• QUESTION_MESSAGE  <br>• PLAIN_MESSAGE|
|optionType|Define o conjunto de botões que irá aparecer na parte inferior da caixa de diálogo. Exemplos:  <br>• DEFAULT_OPTION  <br>• YES_NO_OPTION  <br>• YES_NO_CANCEL_OPTION  <br>• OK_CANCEL_OPTION|
## Exemplos
### 1° Mostra um diálogo de erro que exibe a mensagem “alerta”:
```java
 JOptionPane.showMessageDialog(null, “alerta”,
          “alerta”, JOptionPane.ERROR_MESSAGE);
```
![[1. Engenharia de Software/attachments/c3e77b4c-4e95-4257-832c-1ca9bc1ad999/Attachments/Untitled.jpeg|Untitled.jpeg]]
### 2° Mosta um painel de informação com as opções Sim/Não e exibe a mensagem: ‘Escolha um:’
```java
JOptionPane.showConfirmDialog(null,"Escolha um:",
          “Escolha um”,JOptionPane.YES_NO_OPTION);
```
![[1. Engenharia de Software/attachments/345b0145-5a67-45cb-ba79-458936073811/Attachments/Untitled.jpeg]]
### 3° Mostrar uma janela de aviso com as opções OK, CANCELAR, o texto ‘Aviso’ no título e a mensagem ‘Clique em OK para continuar:
```java
Object[] options = { “OK”, “CANCELAR” };
      JOptionPane.showOptionDialog(null, “Clique OK para continuar”, “Aviso”,
          JOptionPane.DEFAULT_OPTION, JOptionPane.WARNING_MESSAGE,
              null, options, options[0]);
// retorna um inteiro 
```
![[1. Engenharia de Software/attachments/e77df3d9-3746-495c-8a80-e6a1f6e5561e/Attachments/Untitled.jpeg|Untitled.jpeg]]
### 4° Mostra uma caixa de diálogo solicitando que o usuário digite uma string:
```java
String inputValue = JOptionPane.showInputDialog(“Please input a value”);
```
![[1. Engenharia de Software/attachments/98e08c4a-14f9-4dce-9876-d03ee4ccc1c0/Attachments/Untitled.jpeg|Untitled.jpeg]]
### 5° Mostra uma caixa de diálogo solicitando que o usuário selecione uma item:
```java
Object[] itens = { “MAÇA”, “PERA”, “BANANA” };
      Object selectedValue = JOptionPane.showInputDialog(null,
          “Escolha um item”, “Opçao”,
              JOptionPane.INFORMATION_MESSAGE, null,
                  itens, itens [0]);
// esse retorna o proprio valor 
```
![[1. Engenharia de Software/attachments/51e4f34f-6bf0-47df-a7a7-6c262c4803d7/Attachments/Untitled.jpeg|Untitled.jpeg]]