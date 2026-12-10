No **Mockito**, tanto com `@Mock` quanto com `@Spy`, você pode **alterar o comportamento (stub)** de métodos, mas **usando abordagens diferentes**, dependendo se é _mock_ ou _spy_.
---
## 1. Para `**@Mock**`:
### Use `when(...).thenReturn(...)`
### Exemplo:
```java
@Mock
private List<String> lista;
@Test
public void testeMock() {
    when(lista.size()).thenReturn(10);
    assertEquals(10, lista.size()); // valor simulado
}
```
---
## 2. Para `**@Spy**`:
Como o spy **chama métodos reais por padrão**, usar `when(...).thenReturn(...)` pode **lançar exceções** (como `NullPointerException`, `IndexOutOfBoundsException`, etc.) se o método acessa algo não inicializado.
### A forma segura é usar `doReturn(...).when(...)`
### Exemplo com `@Spy`:
```java
@Spy
private ArrayList<String> lista = new ArrayList<>();
@Test
public void testeSpy() {
    doReturn(20).when(lista).size(); // sobrescreve o comportamento
    assertEquals(20, lista.size());
}
```
---
## Comparação direta
|   |   |   |
|---|---|---|
|Situação|Método recomendado|Exemplo|
|Com **@Mock**|`when(...).thenReturn(...)`|`when(mock.metodo()).thenReturn(valor)`|
|Com **@Spy** (seguro)|`doReturn(...).when(...)`|`doReturn(valor).when(spy).metodo()`|
---
## Por que usar `doReturn().when()` com Spy?
Porque se você fizer:
```java
when(spy.metodo()).thenReturn(valor);
```
→ O método real será executado **antes** do `thenReturn()`, o que pode gerar exceções, efeitos colaterais ou comportamento indesejado.
---
## Outros métodos úteis para alteração de comportamento:
|   |   |
|---|---|
|Método|Uso|
|`thenThrow(...)`|Faz o método lançar exceção. Ex: `when(mock.metodo()).thenThrow(new RuntimeException())`|
|`thenAnswer(...)`|Retorna valor dinâmico baseado nos argumentos. Ex: `when(mock.metodo(anyInt())).thenAnswer(invocation -> ...)`|
|`doThrow(...)`|Versão segura para spies: `doThrow(new Ex()).when(spy).metodo()`|
|`doAnswer(...)`|Versão segura para spies com lógica customizada.|