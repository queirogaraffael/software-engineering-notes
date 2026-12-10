- O Princípio Aberto-Fechado afirma que uma classe deve estar aberta para extensão, mas fechada para modificação(não a modificação em si, mas fechada para novas regras de negocios),ou seja, quando novos comportamentos e recursos precisam ser adicionados no software, devemos estender e não alterar o código fonte original.
- As entidades de software (classes, módulos, funções, etc.) devem ser abertas para extensão, mas fechadas para modificação.
- Há algumas maneiras de atender ao Princípio Aberto-Fechado:
	- Herança
	- Composição
	- Polimorfismo
## Exemplo
Em um sistema hipotético de RH, temos duas classes que representam os contratos de trabalhos dos funcionários de uma pequena empresa, contratados e estágiários. Além de uma classe para processar a folha de pagamento.
```php
<?php
class ContratoClt
{
    public function salario()
    {
        //...
    }
}
class Estagio
{
    public function bolsaAuxilio()
    {
        //...
    }
}
class FolhaDePagamento
{
    protected $saldo;
    
    public function calcular($funcionario)
    {
        if ( $funcionario instanceof ContratoClt ) {
            $this->saldo = $funcionario->salario();
        } else if ( $funcionario instanceof Estagio) {
            $this->saldo = $funcionario->bolsaAuxilio();
        }
    }
}
```
- A classe `FolhaDePagamento` precisa verificar o funcionário para aplicar a regra de negócio correta na hora do pagamento. Supondo que a empresa cresceu e resolveu trabalhar com  
	funcionários PJ, obviamente seria necessário modificar essa classe! Sendo assim, estaríamos quebrando o princípio Open-Closed do SOLID.
- Alguns programadores adicionaria outro if, poém isso não seria uma boa prática. **Alterar uma classe já existente para adicionar um novo comportamento, corremos um sério risco de introduzir bugs em algo que já estava funcionando.**

> **Lembre-se: OCP** preza que uma classe deve estar fechada para alteração e aberta para extensão.

> Separe o comportamento extensível por trás de uma interface e inverta as dependências.
- O que devemos fazer é concentrar nos aspectos essências do contexto, abstraindo-os para uma interface. Se as abstrações são bem definidas, logo o software estará aberto para extensão.
### **Aplicando OCP na prática**
- _Isolar o comportamento extensível atrás de uma interface_
- Podemos criar uma interface com o nome `Remuneravel` contendo o método `remuneracao()`_,_ e fazer com que nossas classes de contrato de trabalho implementem essa interface. Além disso, iremos colocar as regras de calculo de remuneração para suas respectivas classes, dentro do método `remuneracao()`_,_ fazendo com que a classe `FolhaDePagamento` dependa somente da interface `Remuneravel` que iremos criar.
```java
interface Remuneravel {
    double remuneracao();
}
class ContratoClt implements Remuneravel {
    @Override
    public double remuneracao() {
        // Implementação do cálculo de remuneração para Contrato CLT
        // Retorne o valor da remuneração calculada
        return 0.0; // Substitua 0.0 pela lógica real de cálculo
    }
}
class Estagio implements Remuneravel {
    @Override
    public double remuneracao() {
        // Implementação do cálculo de remuneração para Estágio
        // Retorne o valor da remuneração calculada
        return 0.0; // Substitua 0.0 pela lógica real de cálculo
    }
}
class FolhaDePagamento {
    protected double saldo;
    public void calcular(Remuneravel funcionario) {
        this.saldo = funcionario.remuneracao();
    }
}
```
- No contexto desse exemplo, o comportamento extensível se refere à capacidade de adicionar novos tipos de contratos de trabalho ou formas de calcular a remuneração sem modificar o código existente. Isso é alcançado através do uso da interface `Remuneravel`.
- Por exemplo, se precisarmos adicionar um novo tipo de contrato, como um contrato temporário ou um contrato de freelancer, podemos simplesmente criar uma nova classe que implemente a interface `Remuneravel` e forneça sua própria implementação para o método `remuneracao()`. Não precisamos alterar a classe `FolhaDePagamento` ou qualquer outra classe existente para lidar com esse novo tipo de contrato, porque a classe `FolhaDePagamento` só precisa saber que o objeto fornecido a ela é `Remuneravel`, e pode chamar o método `remuneracao()` sem se preocupar com os detalhes específicos da implementação.
- Portanto, o comportamento é extensível porque podemos facilmente estender o sistema adicionando novas classes de contrato de trabalho sem alterar o código existente, desde que elas implementem a interface `Remuneravel`. Isso promove a flexibilidade e a manutenibilidade do código, permitindo que o sistema seja facilmente adaptado a novos requisitos ou cenários.
- Agora a classe `FolhaDePagamento`não precisa mais saber quais métodos chamar para calcular. Ela será capaz de calcular o pagamento corretamente de qualquer novo tipo de funcionário que seja criado no futuro (_ContratoPJ_) — _desde que ele implemente a interface_ `Remuneravel` _—_ sem qualquer necessidade de alteração do seu código fonte. Dessa forma, acabamos de implementar o princípio de Aberto-Fechado do SOLID em nosso código!
- **Open-Closed Principle** também é base para o padrão de projeto [Strategy](https://pt.wikipedia.org/wiki/Strategy) —  
	a sua principal vantagem é a facilidade na adição de novos requisitos, diminuindo as chances de introduzir novos bugs — _ou bugs de menor expressão_ — pois o novo comportamento fica isolado, e o que estava funcionando provavelmente continuara funcionando.