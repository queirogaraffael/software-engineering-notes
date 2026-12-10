O Spring Boot é um módulo do Spring Framework utilizado para criar aplicações autônomas e de nível de produção baseadas no Spring com o mínimo de esforço. Ele é desenvolvido sobre o núcleo do Spring Framework.
O Spring Boot segue uma arquitetura em camadas na qual cada camada se comunica com a camada diretamente abaixo ou acima dela (estrutura hierárquica).
Antes de entender a arquitetura do Spring Boot, precisamos conhecer as diferentes camadas e classes presentes nele. As quatro camadas no Spring Boot são as seguintes:
1. **Camada de Apresentação**
2. **Camada de Negócios**
3. **Camada de Persistência**
4. **Camada de Banco de Dados**
![[1. Engenharia de Software/attachments/8c79ae0b-97b1-405e-9417-d331ff170b63/Attachments/Untitled.png|Untitled.png]]
### Arquitetura do Spring Boot
- **Camada de Apresentação**: A camada de apresentação lida com as requisições HTTP, traduz os parâmetros JSON para objetos, autentica a requisição e a transfere para a camada de negócios. Em resumo, consiste nas visualizações, ou seja, a parte frontend.
- **Camada de Negócios**: A camada de negócios lida com toda a lógica de negócios. Consiste em classes de serviço e utiliza serviços fornecidos pelas camadas de acesso a dados. Também realiza a autorização e validação.
- **Camada de Persistência**: A camada de persistência contém toda a lógica de armazenamento e traduz objetos de negócios para e a partir de linhas do banco de dados.
- **Camada de Banco de Dados**: Na camada de banco de dados, operações CRUD (criar, recuperar, atualizar, excluir) são realizadas.
### Fluxo da Arquitetura do Spring Boot
![[1. Engenharia de Software/attachments/31c34432-1b59-4c80-85c6-402a119f27e7/Attachments/Untitled.png|Untitled.png]]
- Temos classes de validador, classes de visualização e classes utilitárias.
- O Spring Boot usa todos os módulos do Spring, como Spring MVC, Spring Data, etc. A arquitetura do Spring Boot é a mesma que a arquitetura do Spring MVC, exceto por um detalhe: não há necessidade de classes DAO e DAOImpl no Spring Boot.
- Cria uma camada de acesso a dados e realiza operações CRUD.
- O cliente faz as requisições HTTP (PUT ou GET).
- A requisição vai para o controlador, que mapeia e lida com a requisição. Depois disso, ele chama a lógica de serviço, se necessário.
- Na camada de serviço, toda a lógica de negócios é executada. Ela realiza a lógica nos dados que são mapeados para o JPA com classes modelo.
- Uma página JSP é retornada ao usuário se não ocorrer nenhum erro.
A arquitetura em camadas do Spring Boot permite uma separação clara de responsabilidades e facilita a manutenção e escalabilidade da aplicação. Cada camada tem uma função específica, garantindo que a aplicação seja organizada e eficiente.