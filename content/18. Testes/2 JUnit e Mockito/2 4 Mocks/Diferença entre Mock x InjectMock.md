A diferença entre as anotações `@Mock` e `@InjectMocks` no contexto de testes com Mockito é fundamental para entender como os objetos são simulados (mockados) e como são injetados nos testes.
---
### `@Mock`
- **O que faz:** Cria um _mock_ (um objeto simulado) da classe especificada.
- **Uso:** Usado quando você quer simular o comportamento de uma dependência.
- **Exemplo no seu código:**
    
	```java
	@Mock
	private LocacaoDao locacaoDao;
	@Mock
	private SPCService spcService;
	```
    
	Aqui, você está dizendo: "Mockito, crie objetos falsos (mocks) dessas classes para eu poder usá-los no teste sem depender da implementação real."
    
---
### `@InjectMocks`
- **O que faz:** Cria uma instância real da classe anotada **e injeta os mocks** criados com `@Mock` (ou `@Spy`) nas dependências dela.
- **Uso:** Usado para testar uma classe com suas dependências já mockadas automaticamente.
- **Exemplo no seu código:**
    
	```java
	@InjectMocks
	private LocacaoService locacaoService;
	```
    
	Aqui, você está dizendo: "Mockito, crie uma instância real de `LocacaoService` e injete nela os mocks de `LocacaoDao` e `SPCService`."
    
---
### Como isso funciona junto?
```java
@Mock
private LocacaoDao locacaoDao;
@Mock
private SPCService spcService;
@InjectMocks
private LocacaoService locacaoService;
```
O Mockito vai:
1. Criar mocks para `LocacaoDao` e `SPCService`.
2. Criar um `LocacaoService`.
3. Injetar os mocks `locacaoDao` e `spcService` dentro do `LocacaoService` (por construtor, setter ou campo, dependendo da implementação da classe).
---
### Resumo
|   |   |
|---|---|
|Anotação|Responsabilidade|
|`@Mock`|Cria objetos falsos para simular dependências|
|`@InjectMocks`|Cria o objeto real da classe testada e injeta os mocks nela|