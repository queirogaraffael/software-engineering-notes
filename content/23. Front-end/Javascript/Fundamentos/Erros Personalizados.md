### Por que Criar Erros Personalizados?
Em JavaScript, você pode simplesmente usar `throw new Error("Algo deu errado!")`. No entanto, criar seus próprios tipos de erro oferece vantagens importantes:
- **Identificação Clara:** Você sabe exatamente de onde o erro veio e qual tipo de problema ocorreu (ex: `ErroDeAutenticacao`, `ErroDeConexao`).
- **Tratamento Específico:** Permite que você use um bloco `catch` para lidar apenas com um tipo particular de erro, ignorando outros.
- **Código Mais Legível:** O nome do erro descreve o problema, tornando o código mais fácil de entender e depurar.
---
### Sintaxe Básica
Para criar um erro personalizado, você deve criar uma classe que **herda da classe** `**Error**` **nativa** do JavaScript.
A classe `Error` já fornece propriedades essenciais como `message` e o `stack trace` (o rastro de chamadas da função).
```jsx
class ErroPersonalizado extends Error {
  constructor(message) {
    super(message); // Chama o construtor da classe base (Error)
    this.name = 'ErroPersonalizado'; // Define o nome para identificação
  }
}
// Exemplo de uso:
throw new ErroPersonalizado('Algo deu errado!');
```
- `extends Error`: Faz com que sua classe herde todas as funcionalidades de um erro padrão.
- `super(message)`: Essencial! Garante que a mensagem e a pilha de erros sejam configuradas corretamente pela classe `Error`.
- `this.name = 'ErroPersonalizado'`: É uma boa prática definir a propriedade `name`, pois ela facilita a identificação do tipo de erro no `catch`.
---
### Exemplo Prático: Tratamento Seletivo
A principal razão para usar erros personalizados é a capacidade de **tratar diferentes tipos de erros de forma diferente**. Isso é feito usando o operador `instanceof`.
Vamos supor que você tenha uma função que pode lançar dois tipos de erro: um `ErroDeUsuarioInvalido` e um `ErroDeRede`.
JavaScript
```jsx
// Classes de erro personalizadas
class ErroDeUsuarioInvalido extends Error {
  constructor(message) {
    super(message);
    this.name = 'ErroDeUsuarioInvalido';
  }
}
class ErroDeRede extends Error {
  constructor(message) {
    super(message);
    this.name = 'ErroDeRede';
  }
}
// Função de exemplo que lança erros
function validarUsuario(usuario) {
  if (usuario.id === null) {
    throw new ErroDeUsuarioInvalido('ID do usuário não pode ser nulo.');
  }
  // Suponha uma verificação de rede aqui que falhe
  throw new ErroDeRede('A conexão com o servidor falhou.');
}
// Tratamento de erros
try {
  validarUsuario({ id: null });
} catch (erro) {
  if (erro instanceof ErroDeUsuarioInvalido) {
    console.log(`Erro de Validação: ${erro.message}`);
    // Exibir uma mensagem específica na interface
  } else if (erro instanceof ErroDeRede) {
    console.log(`Erro de Conexão: ${erro.message}`);
    // Tentar reconectar ou exibir um ícone de "offline"
  } else {
    // Para todos os outros erros não previstos
    console.error(`Ocorreu um erro inesperado: ${erro.message}`);
  }
}
```
Usar `instanceof` dentro do seu bloco `catch` permite que você crie lógicas de tratamento precisas e evite o código bagunçado.