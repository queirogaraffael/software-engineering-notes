## Objetivo
Todas as demonstrações utilizam uma collection chamada:
```
pessoas
```
Ela possui campos suficientes para demonstrar:
- single index;
- compound index;
- text index;
- TTL;
- sparse;
- multikey.
---
# Documento Pessoa
```java
@Document(collection="pessoas")
public class Pessoa {
    @Id
    private String id;
    @Indexed(unique=true)
    private String email;
    private String nome;
    private String cidade;
    private Integer score;
    @Indexed(sparse=true)
    private String telefone;
    @TextIndexed
    private String bio;
    @Indexed(expireAfterSeconds=3600)
    private Instant criadoEm;
    private List<String> tags;
    private Double salario;
    private Integer idade;
}
```
---
# Índices criados
A classe demonstra:
|Campo|Índice|
|---|---|
|email|Unique Index|
|nome|Single Field|
|cidade + score|Compound|
|telefone|Sparse|
|bio|Text|
|criadoEm|TTL|
|tags|Multikey|
---
# Criação automática de índices
Spring Data pode criar índices automaticamente.
Configuração:
```yaml
spring:
 data:
  mongodb:
   auto-index-creation:true
```
Quando habilitado:
```java
@Indexed
private String email;
```
gera:
```jsx
db.pessoas.createIndex({
 email:1
})
```
---
# Produção
Em produção:
```yaml
auto-index-creation:false
```
Motivos:
- criação automática pode acontecer no startup;
- grandes collections podem levar tempo;
- alterações podem impactar performance.
Normalmente utiliza-se:
- migrations;
- scripts mongosh;
- pipeline CI/CD.