Esse guia explica de forma simples e prática a diferença entre dois plugins muito usados em projetos Spring Boot com Maven.
---
## `maven-compiler-plugin`
O **maven-compiler-plugin** é o compilador do Maven. Ele funciona como o **javac** (compilador do Java), mas integrado ao Maven.
### O que ele faz:
- Pega o código `.java` e transforma em `.class` (bytecode).
- Garante que a versão do Java usada é a configurada em `<source>` e `<target>`.
- Suporta **processadores de anotação**, como:
	- **Lombok** → gera getters, setters, builders etc.
	- **MapStruct** → gera código de mapeamento entre objetos.
Resultado: Seu código (mais o que for gerado pelas anotações) é compilado e salvo em `target/classes`.
O que ele **não faz**:
- Não cria o jar final.
- Não junta dependências.
- Não embute servidor.
Ele é apenas a etapa **compilar → gerar** `**.class**`.
---
## `spring-boot-maven-plugin`
Esse plugin é o **empacotador oficial** do Spring Boot. Ele entra em ação **depois que o código já foi compilado**.
### O que ele faz:
- Junta o bytecode (`.class`) do projeto.
- Coloca todas as bibliotecas externas necessárias.
- Embute o servidor (Tomcat, Jetty ou Undertow).
- Gera o famoso **fat jar** executável.
Resultado: um único arquivo `.jar` pronto para rodar em qualquer lugar com:
```bash
java -jar meuapp.jar
```
Ele é o **empacotador + entregador** da aplicação.
---
## Linha de Montagem do Maven
1. **maven-compiler-plugin** → pega o “material cru” (seu código) e monta as peças (bytecode).
2. **spring-boot-maven-plugin** → pega essas peças + dependências + servidor e coloca tudo dentro de uma caixa única (jar executável).
---
## Resumo Rápido
- `**maven-compiler-plugin**` → apenas compila.
- `**spring-boot-maven-plugin**` → empacota tudo para rodar direto.