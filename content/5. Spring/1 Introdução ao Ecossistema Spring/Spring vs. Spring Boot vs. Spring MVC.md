### Spring vs. Spring Boot
**Spring**:
- O Spring Framework é o framework de desenvolvimento de aplicações mais popular em Java.
- A principal característica do Spring é a Injeção de Dependência ou Inversão de Controle (IoC), permitindo o desenvolvimento de aplicações com baixo acoplamento.
- Ideal para usar quando o tipo ou características da aplicação estão claramente definidos.
**Spring Boot**:
- O Spring Boot é um módulo do Spring Framework.
- Facilita a criação de aplicações autônomas com configurações mínimas ou inexistentes.
- Ideal para desenvolver aplicações Spring simples ou serviços RESTful.
**Comparação Principal**:
|   |   |
|---|---|
|**Spring**|**Spring Boot**|
|Framework amplamente usado para construir aplicações Java EE.|Amplamente usado para desenvolver APIs REST.|
|Simplifica o desenvolvimento Java EE, aumentando a produtividade dos desenvolvedores.|Reduz o tamanho do código e facilita o desenvolvimento de aplicações Web.|
|Principal característica: Injeção de Dependência.|Principal característica: Autoconfiguração, configurando classes automaticamente conforme necessário.|
|Permite o desenvolvimento de aplicações com baixo acoplamento.|Cria aplicações autônomas com menos configuração.|
|Requer que o desenvolvedor escreva muito código boilerplate para tarefas mínimas.|Reduz o código boilerplate.|
|Necessário configurar o servidor explicitamente para testar o projeto Spring.|Oferece servidores embutidos como Jetty e Tomcat.|
|Não oferece suporte para banco de dados na memória.|Oferece plugins para trabalhar com banco de dados embutido e na memória, como H2.|
|Dependências definidas manualmente no arquivo pom.xml.|Usa conceitos de starters no arquivo pom.xml que gerenciam automaticamente as dependências conforme a necessidade do Spring Boot.|
### Spring Boot vs. Spring MVC
**Spring Boot**:
- Facilita o início rápido do desenvolvimento de uma aplicação baseada no Spring, evitando muito código boilerplate.
- Esconde a complexidade, permitindo que os desenvolvedores comecem rapidamente.
**Spring MVC**:
- Framework Web MVC para construir aplicações web.
- Contém muitos arquivos de configuração para várias capacidades.
- Orientado para o desenvolvimento de aplicações web baseadas em HTTP.
**Comparação Principal**:
|   |   |
|---|---|
|**Spring Boot**|**Spring MVC**|
|Módulo do Spring para empacotar aplicações baseadas no Spring com configurações padrão.|Framework baseado em modelo-visão-controlador (MVC) dentro do Spring.|
|Fornece configurações padrão para construir uma aplicação Spring.|Fornece recursos prontos para construir uma aplicação web.|
|Não requer configuração manual.|Requer configuração manual.|
|Não necessita de um descriptor de implantação.|Requer um descriptor de implantação.|
|Evita código boilerplate e agrupa dependências em uma única unidade.|Especifica cada dependência separadamente.|
|Reduz o tempo de desenvolvimento e aumenta a produtividade.|Leva mais tempo para alcançar o mesmo objetivo.|