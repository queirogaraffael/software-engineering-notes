O Spring Framework é composto por diversos módulos que fornecem funcionalidades específicas para o desenvolvimento de aplicações Java. Esses módulos são agrupados em diferentes categorias para organizar melhor suas funcionalidades. Vamos explorar cada um desses módulos e suas categorias:
![[1. Engenharia de Software/attachments/4baedcba-43d3-4228-b3dd-3066e55222e1/Attachments/Untitled.jpeg|Untitled.jpeg]]
### Core Container
1. **Core**: Este módulo fornece a parte central do framework, incluindo o Inversion of Control (IoC) e a Dependency Injection (DI). Ele permite que os desenvolvedores gerenciem as dependências entre objetos de maneira declarativa.
2. **Beans**: Este módulo é essencial para a manipulação e configuração de beans. Ele define o BeanFactory, que é a implementação fundamental do contêiner IoC do Spring.
3. **Context**: Baseado nos módulos Core e Beans, o módulo Context é uma extensão do BeanFactory e fornece funcionalidades mais avançadas, como suporte a eventos, a possibilidade de utilizar o padrão de design Observer, e a integração com o contexto JNDI (Java Naming and Directory Interface).
4. **Expression Language (EL)**: Este módulo oferece uma poderosa linguagem de expressão que pode ser usada para manipulação e avaliação de expressões, sendo particularmente útil para configuração dinâmica.
### AOP (Aspect-Oriented Programming) e Aspects
1. **AOP**: Este módulo permite a implementação da programação orientada a aspectos (AOP) no Spring. Ele ajuda a separar as preocupações transversais (como logging, transações, etc.) do código de negócios principal.
2. **Aspects**: Este módulo fornece integração com AspectJ, um framework robusto para AOP em Java. Ele permite que os desenvolvedores definam aspectos que podem ser aplicados a pontos de junção definidos no código.
### Instrumentation
1. **Instrumentation**: Este módulo fornece suporte para a instrumentação de classes Java e a implementação de agentes em um ambiente de execução. Isso é útil para tarefas como profiling e monitoramento.
### Data Access/Integration
1. **JDBC**: Facilita o uso do JDBC, simplificando a codificação, a manipulação de exceções e a gestão de conexões ao banco de dados.
2. **ORM (Object-Relational Mapping)**: Integra o Spring com frameworks ORM populares como Hibernate, JPA (Java Persistence API), JDO (Java Data Objects), etc., fornecendo uma maneira consistente de acessar dados.
3. **OXM (Object/XML Mapping)**: Este módulo oferece suporte para a conversão entre objetos Java e XML utilizando ferramentas como JAXB, Castor, e XStream.
4. **JMS (Java Message Service)**: Simplifica a utilização do JMS para envio e recebimento de mensagens entre componentes da aplicação de forma assíncrona.
5. **Transaction**: Gerencia transações declarativas e programáticas, suportando diversos ambientes de transação, como JTA (Java Transaction API), JDBC e gerenciadores de transação de frameworks ORM.
### Web (MVC/Remoting)
1. **Web**: Inclui as funcionalidades básicas necessárias para criar aplicações web com o Spring, como manipulação de recursos, suporte a arquivos multipart e integração com outras tecnologias web.
2. **Servlet**: Um submódulo do Web que fornece suporte específico para o desenvolvimento de aplicações web baseadas em servlets, incluindo Spring MVC (Model-View-Controller).
3. **Struts**: Facilita a integração de aplicações baseadas em Struts com o Spring Framework, permitindo a utilização de recursos do Spring dentro do contexto de Struts.
### Test
1. **Test**: Oferece suporte para testes de unidade e integração de componentes do Spring. Inclui suporte para frameworks de teste como JUnit e TestNG, além de fornecer utilitários específicos para o Spring, como carregadores de contexto e simuladores de objetos (mock objects).
Esses módulos, quando combinados, oferecem uma solução robusta e extensível para o desenvolvimento de aplicações empresariais, cobrindo desde a camada de persistência até a camada de apresentação e além.