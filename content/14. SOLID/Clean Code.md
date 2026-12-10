- Resumo de alguns topicos
- Boas práticas para escrever códigos impecáveis!
- **Somos autores do nosso código**
- **Passamos dez vezes mais tempo lendo o código**
### **Nomes significativos**
- Damos nomes para praticamente tudo: Variáveis, funções, métodos, parâmetros, classes, objetos, arquivos fonte, diretórios, projetos, branchs do controle de versão e etc.
- Devemos escolher nomes que sejam claros e objetivos, que expressam claramente a sua intenção.
### **Use nomes passíveis de busca**
- Não abrevie e evite siglas, exceto se todos conhecerem.
```php
<?php
try {
    // Faz alguma coisa…
} catch (Exception $e) {
    return $e->getMessage();
}
```
- A variável **$e** além de estar abreviada, não é passível de busca, pois a letra “e” sozinha, compõem diversos outros nomes…
### **Evite números mágicos**
- Números mágicos são aqueles números aleatórios que de vez em quando você acaba encontrando no código, eles são _“mágicos”_ porquê se assemelham com o truque de um mágico, sendo necessário uma explicação para que sejam entendidos.
```java
private boolean deveExecutar() {
    String[] gruposAcesso = session.getAttribute("GRUPOSACESSO").split(",");
    for (String grupo : gruposAcesso) {
        if (grupo.trim().equals("10")) {
            return true;
        }
    }
    return false;
}
```
- Você sabe o que significa o número **10**?! Pois é… Para evitar os números mágicos, sempre que possível utilize **constantes** para representar esses valores.
```java
private static final int GRUPO_ADMINISTRADOR = 10;
private boolean deveExecutar() {
    String[] gruposAcesso = session.getAttribute("GRUPOSACESSO").split(",");
    for (String grupo : gruposAcesso) {
        if (grupo.trim().equals(String.valueOf(GRUPO_ADMINISTRADOR))) {
            return true;
        }
    }
    return false;
}
```
## **Condicionais**
### **Utilize booleanos de forma implícita**
```java
// Ruim
for (String grupo : gruposAcesso) {
    if (grupo.trim().equals(String.valueOf(GRUPO_ADMINISTRADOR))) {
        return true;
    }
}
return false;
// Bom
return Arrays.asList(gruposAcesso).contains(String.valueOf(GRUPO_ADMINISTRADOR));
```
- No exemplo acima, estamos verificando se o valor do _grupo administrador_ existe no array _gruposAcesso_ através da função **in_array(),** essa função sempre retorna um boolean, sendo assim faz muito mais sentido retornar o valor da função diretamente!
- Não retorna true ou false
- **Intenção clara:** Expressões booleanas implícitas comunicam claramente a intenção do código. Por exemplo, ao escrever `if (condicao)`, está claro que o código dentro do bloco `if` será executado se a condição for verdadeira, sem a necessidade de verificar explicitamente se é igual a `true`.
- No entanto, é importante equilibrar a legibilidade e a clareza do código com a complexidade e a eficiência. Em alguns casos, expressões booleanas explícitas podem ser necessárias para tornar a lógica do código mais clara ou para lidar com casos especiais. Portanto, é fundamental avaliar cada situação individualmente e escolher a abordagem que melhor atenda aos requisitos do projeto e às preferências da equipe de desenvolvimento.
### **Evite condicionais negativos**
- Porquê? porque é mais difícil de ler, simples assim! Se você tiver um método que checa um condicional negativo e quiser que esse método retorne **true**  
	quando a condição for verdadeira, você vai ter que utilizar o operador  
	de negação em uma condição que já testa a negação, isso pode acabar  
	confundido um pouco a leitura do código.
```php
?php
//Ruim
function shouldNotProccess() { //Não devo processar
    // ...
}
if (!shouldNotProccess()) { // Devo processar?
    // …
}

//Bom
function shouldProccess() { // Devo processar
    // ...
}
if (!shouldProccess()) { //Não devo processar?
    // …
}
```
### **Encapsule condicionais**
```php
// Ruim
if ("published".equals(article.getState())) {
    // ...
}
// Bom
if (article.isPublished()) {
    // ...
}
```
- Dessa maneira você estimula o reaproveitamento e facilita a manutenção do código, se precisar mudar essa condição um dia, você irá mudar em um único local. Outra vantagem é que você acaba evitando possíveis erros de implementação _— o programador pode escrever “published” de forma errada, por exemplo —_ trazendo pra dentro do objeto a responsabilidade de lidar com o condicional.
## **Comentários**
- **Não comente o óbvio(poluem o código)**
### **Não devem explicar o código**
- Você não deve fazer um comentário para explicar o código, ele deve ser auto explicativo.
```php
<?php
/*Ruim*/
//Nome não pode ser vazio nem nulo
if (!is_empty($nome) && !is_null($nome)) {
}

/*Bom*/
function NomeNaoPodeSerVazioNemNulo($nome) {
    return !is_empty($nome) && !is_null($nome)
}
if (NomeNaoPodeSerVazioNemNulo($nome)) {
}
```
### **Não use comentários para versionar o código**
- Utilize ferramentas apropriadas pra isso, se sua intenção é versionar o código, utilize um controle de versão como o [_Git_](https://git-scm.com/) ou [_Subversion_](https://subversion.apache.org/), por exemplo.
```php
<?php
private function deveExecutar()
{
   $gruposAcesso = explode(',', $_SESSION['GRUPOSACESSO']);
   /* 
     if (in_array(self::GRUPO_ADMINISTRADOR, $gruposAcesso)) {
         return true;
     }
     return false; 
   */
   return in_array(self::GRUPO_ADMINISTRADOR, $gruposAcesso);
}
```
## **Funções**
### **Dê preferência para funções nativas**
- Além de limpar o código economizando algumas linhas, as funções nativas são executas mais rápidas.
- **Reutilização de código**: Se você planeja usar a mesma funcionalidade em vários lugares do seu código ou em diferentes projetos, pode ser útil encapsular essa funcionalidade em uma função  
	personalizada para facilitar a reutilização e manutenção.
### **Funções pequenas!**
- Você tem uma função que é composta por várias linhas de códigos? Então você tem um problema! Funções com várias linhas são difíceis de serem entendidas e praticamente impossíveis de serem testadas. Outro ponto negativo, é que sua função provavelmente tem mais de uma responsabilidade, o que quebra o conceito de _Single responsibility principle_ do SOLID.
### **Evite o uso de flags como parâmetro**
- **booleano como argumento de função**
- Porquê? porque o uso de _flags_ indicam que essa função faz mais de uma coisa. Lembre-se, funções devem fazer apenas uma coisa.
  
Claro que o _Clean Code_ não se limita somente nos tópicos citados acima, na verdade o assunto é bem amplo. Mas, o intuito desse artigo é instigar você a buscar e estudar mais sobre o assunto.