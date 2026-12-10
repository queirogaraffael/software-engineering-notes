Os princípios REST (Representational State Transfer) são um conjunto de restrições arquiteturais para sistemas distribuídos. REST foi introduzido por Roy Fielding em sua tese de doutorado em 2000. Aqui estão os princípios principais:
### 1. Cliente-Servidor:
- Separação de preocupações entre o cliente e o servidor. O cliente lida com a interface do usuário, enquanto o servidor gerencia a lógica e o armazenamento dos dados.
### 2. Sem Estado (Stateless):
- Cada requisição do cliente ao servidor deve conter todas as informações necessárias para entender e processar o pedido. O servidor não deve armazenar informações de estado sobre o cliente entre requisições.
### 3. Cacheável:
- As respostas devem ser explicitamente rotuladas como cacheáveis ou não cacheáveis para evitar que clientes reutilizem dados obsoletos. Isso melhora a eficiência do sistema.
### 4. Interface Uniforme:
- A uniformidade na interface é o princípio central do design RESTful. Ela é dividida em quatro restrições:
- Identificação dos Recursos: Recursos são identificados em pedidos usando URIs (Uniform Resource Identifiers).
- Manipulação de Recursos através de Representações: Clientes interagem com recursos utilizando suas representações (como JSON ou XML).
- Mensagens Autodescritivas: Cada mensagem contém informações suficientes para descrever como processar a mensagem.
- Hipermídia como Motor do Estado da Aplicação (HATEOAS): Clientes interagem com a aplicação inteiramente através de hipermídia fornecida dinamicamente pelos aplicativos.
### 5. Sistema em Camadas:
- A arquitetura pode ser composta de camadas hierárquicas. Cada camada não pode "ver" além da camada imediata com a qual está interagindo. Isso melhora a escalabilidade e a segurança.
### 6. Código sob Demanda (opcional):
- Servidores podem fornecer código executável ao cliente, como scripts JavaScript. Este é um princípio opcional.
  
Esses princípios garantem que os sistemas RESTful sejam escaláveis, eficientes e mantenham uma separação clara entre as preocupações do cliente e do servidor.