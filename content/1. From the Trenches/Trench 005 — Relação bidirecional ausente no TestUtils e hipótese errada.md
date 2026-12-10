## **Problema**
Ao buscar os dados do usuário autenticado via `/me`, o endpoint retornava corretamente os dados da entidade `Usuario`, mas os campos de `Funcionario` e `Cliente` chegavam sempre nulos. O comportamento era consistente: passava localmente nos primeiros testes, começou a falhar no pipeline e depois se manifestou em todos os ambientes de teste.
## **Contexto**
- Stack: Spring Boot, Spring Security, JPA, JUnit, MockMvc
- A arquitetura associava um `Usuario` a um `Funcionario` ou `Cliente` por meio de um relacionamento `@OneToOne` bidirecional
- O objetivo era retornar um `UserContextDTO` com os dados completos da entidade relacionada ao usuário autenticado
- Os testes eram de integração, usando MockMvc com autenticação real via token
## **O que tentei**
A primeira hipótese foi sobre o Spring Security context. Quando `getAuthenticatedUser()` retornava o `Usuario` do contexto de segurança, eu acreditava que as entidades relacionadas (`Funcionario`, `Cliente`) não eram carregadas junto, já que o Spring Security não é responsável por hidratar o grafo de objetos JPA. Parecia razoável.
Com base nisso, modifiquei o serviço para forçar o carregamento das entidades relacionadas via query explícita, garantindo que o `JOIN FETCH` trouxesse `Funcionario` e `Cliente` junto com o `Usuario`. O teste continuou falhando.
Foi quando mudei o foco: em vez de continuar alterando a aplicação, fui debugar o dado que chegava no teste. Inspecionando o objeto `Funcionario` criado pelo `TestUtils`, percebi que o campo `usuario` dentro de `Funcionario` estava populado, mas o campo `funcionario` dentro de `Usuario` estava nulo. A relação existia em um sentido, mas não no outro.
O problema estava no `TestUtils`. Ao criar um `Funcionario`, o código associava `usuario` ao `funcionario`, mas não fazia o caminho inverso: `usuario.setFuncionario(funcionario)` estava ausente. O JPA persiste o lado que possui a `@JoinColumn`, que nesse caso é `Funcionario`. O lado mapeado com `mappedBy` em `Usuario` depende da configuração em memória para estar disponível dentro da mesma sessão, e como a linha inversa não existia, o campo chegava nulo em tempo de teste.
## **Solução**
Adicionar a linha `usuario.setFuncionario(funcionario)` no `TestUtils`, antes de persistir, foi suficiente para resolver. A aplicação não tinha bug nenhum. A query com `JOIN FETCH` que adicionei durante a investigação era desnecessária e foi revertida.
```java
funcionario.setUsuario(usuario);
usuario.setFuncionario(funcionario); // linha que estava ausente
```
## **Lição**
A hipótese inicial sobre o Spring Security context era plausível, mas nunca foi verificada antes de virar solução. O erro estava na infraestrutura de testes, não na aplicação, e só ficou visível quando a debugação foi direcionada ao dado em si, não à lógica de negócio.
Antes de alterar a aplicação para corrigir um comportamento inesperado, vale isolar onde o dado quebra: na criação, na persistência, no carregamento ou na serialização. Nesse caso, o dado nunca foi criado corretamente para começar.
Mudar a aplicação para compensar um erro no teste é o tipo de solução que passa, mas esconde o problema real.