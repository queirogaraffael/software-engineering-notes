A Programação Orientada a Objetos (POO) é uma forma de organizar o código em torno de "objetos" que combinam dados (propriedades) com comportamentos (métodos). Os quatro pilares da POO são: **Classes**, **Encapsulamento**, **Herança** e **Polimorfismo**.
---
### 1. Classes e Objetos (O Básico)
Uma **classe** é como um molde ou uma planta. Ela define a estrutura e o comportamento que todos os objetos criados a partir dela terão. Um **objeto** é uma instância concreta dessa classe.
### Sintaxe Básica
```jsx
// A palavra-chave 'class' cria nosso molde
class Produto {
  
  // O 'constructor' cria e inicializa o objeto.
  // Ele é executado automaticamente quando usamos 'new'.
  constructor(nome, preco) {
    this.nome = nome;
    this.preco = preco;
  }
  
  // 'descrever' é um método que todo objeto Produto terá.
  descrever() {
    return `${this.nome} custa R$ ${this.preco.toFixed(2)}.`;
  }
}
// A palavra-chave 'new' cria uma instância (objeto)
const livro = new Produto("O Senhor dos Anéis", 75.50);
const caneta = new Produto("Caneta Esferográfica", 2.00);
console.log(livro.descrever());   // Saída: "O Senhor dos Anéis custa R$ 75.50."
console.log(caneta.preco);       // Saída: 2
```
O `this` dentro da classe se refere ao objeto específico que está sendo criado.
---
### 2. Encapsulamento
Encapsulamento é o princípio de proteger os dados de um objeto, controlando como eles podem ser acessados ou modificados. Em JavaScript, isso é feito com campos privados, que usam o prefixo `#`. Eles só podem ser acessados por métodos da própria classe.
```jsx
class Inventario {
  // \#itens é um campo privado. Ele não pode ser acessado de fora.
  \#itens;
  \#capacidadeMaxima;
  constructor(capacidade) {
    this.\#itens = [];
    this.\#capacidadeMaxima = capacidade;
  }
  adicionarItem(item) {
    if (this.\#itens.length < this.\#capacidadeMaxima) {
      this.\#itens.push(item);
      console.log(`"${item}" foi adicionado ao inventário.`);
    } else {
      console.log("Inventário cheio! Não é possível adicionar mais itens.");
    }
  }
  // Método público que permite ver os itens de forma controlada.
  listarItens() {
    return [...this.\#itens]; // Retorna uma cópia
  }
}
const minhaMochila = new Inventario(3);
minhaMochila.adicionarItem("Poção de Cura");
minhaMochila.adicionarItem("Espada Curta");
minhaMochila.adicionarItem("Escudo de Madeira");
minhaMochila.adicionarItem("Elmo de Ferro"); // Saída: Inventário cheio!
// ERRO! Tentativa de acessar um campo privado diretamente.
// minhaMochila.\#itens.push("Item Ilegal");
```
---
### 3. Herança
Herança permite que uma classe (a classe filha ou subclasse) herde propriedades e métodos de outra classe (a classe pai ou superclasse). Isso ajuda a reutilizar código e criar hierarquias.
A palavra-chave `extends` é usada para criar a herança.
```jsx
// Classe Pai (Superclasse)
class Animal {
  constructor(nome) {
    this.nome = nome;
    this.estaVivo = true;
  }
  emitirSom() {
    console.log(`${this.nome} faz um som genérico.`);
  }
}
// Classe Filha que herda de Animal
class Cachorro extends Animal {
  constructor(nome, raca) {
    // É obrigatório chamar o construtor da classe pai (Animal).
    super(nome);
    this.raca = raca;
  }
  // Adiciona um método específico da classe Cachorro
  latir() {
    console.log(`${this.nome} late: Au Au!`);
  }
}
const meuCachorro = new Cachorro("Rex", "Pastor Alemão");
meuCachorro.emitirSom(); // Método herdado da classe Animal
meuCachorro.latir();     // Método próprio da classe Cachorro
```
---
### 4. Polimorfismo
Polimorfismo significa "muitas formas". É a capacidade de objetos de diferentes classes de responderem de forma diferente ao mesmo método. Em JavaScript, isso é flexível e é uma característica do "Duck Typing".
```jsx
// Classe base que define um método que será sobrescrito
class FormaGeometrica {
  calcularArea() {
    console.log("Forma genérica não tem uma área definida.");
  }
}
class Circulo extends FormaGeometrica {
  constructor(raio) {
    super();
    this.raio = raio;
  }
  
  // Sobrescreve (override) o método da classe pai
  calcularArea() {
    return Math.PI * this.raio ** 2;
  }
}
class Retangulo extends FormaGeometrica {
  constructor(largura, altura) {
    super();
    this.largura = largura;
    this.altura = altura;
  }
  calcularArea() {
    return this.largura * this.altura;
  }
}
// Criamos um array com objetos de diferentes classes
const formas = [
  new Circulo(5), 
  new Retangulo(4, 6)
];
// O JavaScript não se importa com a classe. Ele apenas chama o método 'calcularArea()'.
formas.forEach(forma => {
  console.log(`A área é: ${forma.calcularArea()}`);
});
// Saída: 
// A área é: 78.5398...
// A área é: 24
```
---
### 5. POO com TypeScript (Segurança de Tipos)
O **TypeScript** adiciona um sistema de tipos à POO, garantindo que as propriedades e os parâmetros dos métodos tenham o tipo correto. Isso ajuda a prevenir erros antes mesmo de o código ser executado.
```jsx
// Definimos os tipos das propriedades com antecedência
class Carro {
  marca: string;
  ano: number;
  velocidade: number;
  constructor(marca: string, ano: number) {
    this.marca = marca;
    this.ano = ano;
    this.velocidade = 0;
  }
  // Definimos o tipo dos parâmetros do método
  acelerar(aumento: number): void {
    this.velocidade += aumento;
    console.log(`Nova velocidade: ${this.velocidade} km/h`);
  }
}
const meuCarro = new Carro("Toyota", 2022);
// OK: O parâmetro é do tipo number
meuCarro.acelerar(50);
// ERRO! O TypeScript pegaria este erro ANTES do código rodar.
// meuCarro.acelerar("muito rápido"); 
// Saída: Argumento do tipo 'string' não é atribuível ao parâmetro do tipo 'number'.
```
Essa checagem de tipos estática é uma das principais vantagens do TypeScript para projetos maiores e mais complexos.