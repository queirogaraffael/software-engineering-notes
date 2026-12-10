- Conceito de pacotes e sua importância.
- Contexto de variáveis.
- Entender o uso da declaração import.
# Introdução aos Pacotes Java
## O que são Pacotes?
- Um mecanismo de organização de classes e interfaces em Java.
- Utilizados para evitar conflitos de nomes e organizar código de maneira hierárquica.
## Estrutura de Pacotes:
- Os pacotes são representados por diretórios no sistema de arquivos.
- A convenção de nomenclatura segue a ordem inversa dos domínios de internet, por exemplo:
	- com.example.minhaplicacao
## Exemplos de pacotes:
### Domínio
- Agrupa classes relacionadas a um domínio específico da aplicação.
- Classes nesse pacote geralmente são mapeadas para tabelas em um banco de dados.
	- Exemplo: Usuario, Produto, Tarefa.
### Serviço
- Contém classes responsáveis pela lógica de negócios da  
	aplicação.
- Implementa operações que atuam nos dados do domínio.
	- Exemplo: UsuarioService, ProdutoService, TarefaService.
### Utilitários
- Classe de utilidade comuns, que fornecem funcionalidades reutilizáveis em toda a aplicação.
- Podem incluir métodos estáticos para operações comuns.
	- Exemplo: StringUtil, ConversaoUtil, NumberFormatter.
# Contexto de Variáveis
### Variáveis Locais
- Definidas dentro de métodos, construtores ou blocos.
- Limitadas ao escopo em que são declaradas.
### Variáveis de Instância
- Pertencem a uma instância específica de uma classe.
- São inicializadas quando uma instância da classe é criada.
### Variáveis de Classes (ou Estáticas)
- Pertencem à classe em si, não a uma instância específica.
- São compartilhadas entre todas as instâncias da classe.
# Import Java
### Declaração de ‘import’
- Utilizada para tornar visíveis as classes de outros pacotes.
- Pode ser usada para importar classes individuais ou pacotes inteiros.
### Sintaxe
```java
import pacote.Classe; // Importar uma classe específica
import pacote.*; // Importar todas as classes de um pacote
```