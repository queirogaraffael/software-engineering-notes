### **Uma classe deve ter um, e somente um, motivo para mudar.**
- Esse princípio declara que uma classe deve ser especializada em um único assunto e possuir apenas uma responsabilidade dentro do software, ou seja, a classe deve ter uma única tarefa ou ação para executar.
- **God Class** _**— Classe Deus:** Na programação orientada a objetos, é uma classe que sabe demais ou faz demais._
- Pode ser aplicado em métodos e funções
### Exemplo
```php
<?php
class Order
{
    public function calculateTotalSum(){/*...*/}
    public function getItems(){/*...*/}
    public function getItemCount(){/*...*/}
    public function addItem($item){/*...*/}
    public function deleteItem($item){/*...*/}
    public function printOrder(){/*...*/}
    public function showOrder(){/*...*/}
    public function load(){/*...*/}
    public function save(){/*...*/}
    public function update(){/*...*/}
    public function delete(){/*...*/}
}
// Reference: https://www.apphp.com/tutorials/index.php?page=solid-principles-in-php-examples
```
- A classe _Order_ viola o SRP porque realiza 3 tipos distintos de tarefas. Além de lidar com as informações do pedido, ela também é responsável pela exibição e manipulação dos dados. Lembre-se, o princípio da responsabilidade única preza que _uma classe deve ter um, e somente um, motivo para mudar_**.**
### **A violação do Single Responsibility Principle pode gerar alguns problemas, sendo eles:**
- Falta de coesão — uma classe não deve assumir responsabilidades que não são suas;
- Alto acoplamento — Mais responsabilidades geram um maior nível de  
	dependências, deixando o sistema engessado e frágil para alterações;
- Dificuldades na implementação de testes automatizados — É difícil de [_“mockar”_](https://pt.wikipedia.org/wiki/Objeto_Mock) _esse tipo de classe;_
- Dificuldades para reaproveitar o código;
```php
<?php
class Order
{
    public function calculateTotalSum(){/*...*/}
    public function getItems(){/*...*/}
    public function getItemCount(){/*...*/}
    public function addItem($item){/*...*/}
    public function deleteItem($item){/*...*/}
}
class OrderRepository
{
    public function load($orderID){/*...*/}
    public function save($order){/*...*/}
    public function update($order){/*...*/}
    public function delete($order){/*...*/}
}
class OrderViewer
{
    public function printOrder($order){/*...*/}
    public function showOrder($order){/*...*/}
}
//Reference: https://www.apphp.com/tutorials/index.php?page=solid-principles-in-php-examples
```
- Perceba no exemplo acima que agora temos 3 classes, cada uma cuidando da sua responsabilidade.