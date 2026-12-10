## Conceito
O Spring gerencia comportamentos transversais (como transações) através de **proxies dinâmicos**. Quando você anota um Bean com `@Transactional`, o Spring não modifica sua classe diretamente — ele cria um proxy (via CGLIB ou JDK Dynamic Proxy) que envolve a instância real. O código de gerenciamento da transação vive nesse proxy, não na classe.
O problema do **self-invocation** ocorre quando um método chama outro método da mesma classe usando `this`. Nesse caso, a chamada vai direto para a instância real, ignorando o proxy completamente.
## Como o Proxy funciona
Quando um componente externo (como um Controller) chama um método de um Bean Spring, o fluxo é:
```jsx
Chamador externo → Proxy → Instância real
```
O proxy intercepta a chamada, executa o advice (ex: abre uma transação) e só então delega para a instância real. O ponto crítico: uma vez dentro da instância real, qualquer chamada usando `this` não passa mais pelo proxy.
## Cenário problemático — Self-Invocation
```java
@Service
public class TransactionalService {
    public void methodWithoutTransaction() {
        // "this" aponta para a instância real, não para o proxy
        // A transação em methodWithTransaction() NUNCA será aberta
        this.methodWithTransaction();
    }
    @Transactional
    public void methodWithTransaction() {
        // @Transactional aqui é ignorada quando chamada internamente
    }
}
```
**Fluxo:**
1. Controller chama `methodWithoutTransaction()` no proxy.
2. O proxy verifica: sem `@Transactional`, sem advice. Delega para a instância real.
3. A instância real executa `this.methodWithTransaction()`.
4. Essa chamada vai direto para a instância real, ignorando o proxy.
5. O código de transação nunca é executado.
## Cenário correto — Chamada externa
```java
@Service
public class TransactionalService {
    @Transactional
    public void executeCorrectTransaction() {
        // Chamado diretamente de fora (Controller → Proxy → aqui)
        // O proxy intercepta, abre a transação, e então executa este método
    }
}
```
```java
@RestController
@RequestMapping("/api/proxies")
public class ProxyController {
    @GetMapping("/correct")
    public String runCorrect() {
        service.executeCorrectTransaction(); // passa pelo proxy
        return "Transação criada e comitada com sucesso.";
    }
}
```
## Caso especial: chamada interna a partir de método transacional
Se o método de entrada já possui `@Transactional`, a transação é aberta pelo proxy na entrada. Chamadas internas com `this` para métodos sem anotação ainda participam dessa transação, porque ela já está ativa na thread via `TransactionSynchronizationManager` (ThreadLocal).
```jsx
Proxy abre transação → instância real executa metodoA() → this.metodoB() → 
metodoB() encontra transação ativa na thread → opera dentro dela
```
A transação não foi aberta pelo proxy para `metodoB()`, mas como já estava ativa na thread, qualquer operação de banco de dados executada dentro dele participa do mesmo contexto transacional.
## Regra de ouro
O Spring AOP só intercepta chamadas que entram **de fora do Bean**, passando pelo proxy. Uma vez dentro da instância real, `this` não passa pelo proxy.
- Transação aberta na entrada: permanece válida para chamadas internas.
- Transação não aberta na entrada: `@Transactional` em métodos internos não tem efeito.