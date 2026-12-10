Para manter um código bem estruturado e facilitar a manutenção dos testes unitários, siga estas boas práticas:
**Separação de responsabilidades**
- Cada classe de teste deve testar apenas uma classe da aplicação.
- O nome da classe de teste deve ser o mesmo da classe testada, acrescido de "Test".
	- Exemplo: `LocacaoService.java` → `LocacaoServiceTest.java`
**Testes não vão para produção**
- As classes de teste devem ficar separadas do código-fonte da aplicação e nunca devem ser incluídas no pacote final.
**Estrutura de diretórios**
- O código-fonte da aplicação deve estar em `src/main/java`.
- Os testes devem estar em `src/test/java`.
- O uso da mesma estrutura de pacotes no diretório de testes facilita o acesso a métodos e classes de pacote protegido (default access).
**Exemplo de Estrutura de Diretórios**
```
TestesUnitarios
│── src
│   ├── main
│   │   └── java
│   │       ├── br.ce.wcaquino.entidades
│   │       │   ├── Filme.java
│   │       │   ├── Locacao.java
│   │       │   ├── Usuario.java
│   │       ├── br.ce.wcaquino.servicos
│   │       │   ├── LocacaoService.java
│   │       ├── br.ce.wcaquino.utils
│   │           ├── DataUtils.java
│   ├── test
│       └── java
│           ├── br.ce.wcaquino.servicos
│               ├── LocacaoServiceTest.java
```
**Execução de Testes**
- Utilize a anotação `@Test` para definir métodos de teste. O nome do método não precisa seguir um padrão específico, mas deve ser descritivo.
- Para rodar um teste individualmente, basta posicionar o cursor sobre o nome do método e executar a opção correspondente na IDE.
**Feedback Visual dos Testes**
- **Barra verde** → Todos os testes passaram.
- **Barra vermelha** → Pelo menos um teste falhou.