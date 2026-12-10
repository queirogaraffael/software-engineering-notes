## 📝 Exercícios de "Criando serviços WEB com REST e IOT"
Abaixo estão transcritos os exercícios presentes no material, abrangendo questões de múltipla escolha e análise sobre Web Services, REST, HTTP e Arquiteturas.
---
### Questões Abertas (Página 33)
1. Cite uma arquitetura WEB diferente da cliente-servidor. Quais as vantagens e desvantagens em relação à cliente-servidor?
---
### Questões de Múltipla Escolha e Julgamento
### Questão 1 (FUNDATEC - 2023)
São métodos HTTP comumente utilizados por APIs RESTful, EXCETO:
A. PUSH
B. DELETE
C. PUT
D. GET
E. POST
### Questão 2 (FCC - 2023)
Um analista deseja fazer uma requisição HTTP de busca, usando query parameters, em uma API REST. O caminho da API de processos em que será realizada a busca é http://MPEPB123/processos. Utilizando o método GET, para requisitar o número de processo 0001842672017 (parâmetro numeroProc) e o número de OAB do advogado 28H418 (parâmetro numeroOABAdv), ele deve utilizar:
A. http://MPEPB123/processos?numeroProc=0001842672017&numeroOABAdv=28H418
B. http://MPEPB123/processos&numeroProc=0001842672017, numeroOABAdv=28H418
C. http://MPEPB123/processos/$numeroProc=0001842672017&numeroOABAdv=28H418
D. http://MPEPB123/processos numeroProc=0001842672017 & numeroOABAdv=28H418
E. http://MPEPB123/processos/{"numeroProc":"0001842672017","numeroOABAdv":"28H418"}
### Questão 3 (VUNESP - 2023)
Web services RESTful são tipicamente usados com HTTP e JSON. No contexto do HTTP, conforme especificação, assinale a alternativa que contém somente métodos idempotentes.
A. GET e DELETE.
B. GET e POST.
C. POST e PUT.
D. HEAD e POST.
E. DELETE e PATCH.
_(Notas auxiliares sobre Idempotência fornecidas no material:_
- _`GET /pageX HTTP/1.1` é idempotente. Chamado diversas vezes em sequência, ele vai retornar o mesmo resultado._
- _`POST /add_row HTTP/1.1` não é idempotente. Se ele for chamado diversas vezes, ele adicionará novas entradas._
- _`DELETE /idX/delete HTTP/1.1` é idempotente, mesmo que o código de status mude entre requisições (ex: 200 na primeira, 404 nas seguintes).)_
### Questão 4 (NOSSO RUMO - 2023)
No REST, uma requisição HTTP é equivalente a uma chamada de um _ _ _ _ _ _ _ em um objeto residente no _ _ _ _ _ _ _.
Assinale a alternativa que preenche correta e respectivamente as lacunas.
A. banco de dados / cliente
B. método / servidor
C. programa externo / processador
D. recurso / transmissor
E. direcionador / código fonte
### Questão 5 (VUNESP - 2023)
No contexto de web services, dentre as características a seguir, aquela que viola uma das restrições impostas pelo estilo arquitetural REST (Representational State Transfer) é:
A. o uso de XML na troca de requisições e respostas, no lugar de JSON.
B. a possibilidade de clientes ou intermediários na comunicação realizarem cache de respostas, quando estas se definirem como cacheable.
C. o uso de outro protocolo, que não o HTTP, para troca de mensagens.
D. a possibilidade de um cliente solicitar a exclusão de um recurso no servidor.
E. o armazenamento no servidor, entre requisições, de informações de contexto do cliente ou estado de sessão.
### Questão 6 (Consulplan - 2023)
REST funciona por meio de métodos HTTP que permitem criar; atualizar; deletar; e, consultar dados. O método HTTP responsável por ser o mecanismo usado por um cliente para verificar a existência de um recurso e descobrir metadados sobre ele, não recuperando dados do recurso, é:
A. GET.
B. JSON.
C. HEAD.
D. PATCH.
E. OPTIONS.
### Questão 7 (CESPE/CEBRASPE - 2023)
Julgue os itens a seguir, acerca de API e REST.
I. Uma application programming interface (API) define as regras que necessitam ser seguidas para se comunicar com outros sistemas de software, podendo ser utilizada para compartilhar recursos e fornecer serviços da Web.
II. Na representational state transfer (REST), a ausência de estado refere-se ao método de comunicação, no qual o servidor completa cada solicitação do cliente, independentemente de todas as solicitações anteriores.
III. Em uma API RESTful o envio da mesma solicitação PUT várias vezes em um serviço da Web RESTful é equivalente a uma única invocação de solicitação.
Assinale a opção correta.
A. Nenhum item está certo.
B. Apenas o item I está certo.
C. Apenas o item II está certo.
D. Apenas o item III está certo.
E. Todos os itens estão certos.
### Questão 8 (Consulplan - 2023)
REST (Representational State Transfer) é um estilo de arquitetura baseado em um conjunto de princípios que descrevem como os recursos em rede são definidos e endereçados. São consideradas características do REST, EXCETO:
A. Armazena informações de estado entre troca de mensagens.
B. O identificador de recurso é o caminho URI (ou URL) onde o serviço se encontra.
C. Serviços compartilham um contrato uniforme e este contrato é definido por meio de métodos HTTP.
D. Tem baixa sobrecarga de comunicação em relação ao SOAP por receber e transmitir mensagens no formato JSON.
E. Trabalha com o conceito de contrato uniforme (uniform contract), não sendo necessário definir contratos individuais para cada Web service.
### Questão 9 (FCC - 2023)
A resposta do servidor da API RESTful contém um código de status de três dígitos que comunica o sucesso ou a falha da solicitação. O código 201 indica:
A. que o servidor não pode processar uma solicitação incorreta.
B. recurso não encontrado.
C. resposta de êxito do método POST.
D. que o cliente não tem direitos de acesso ao recurso.
E. que a URI do recurso requerido foi mudada temporariamente.
### Questão 10 (FEPESE - 2022)
REST e SOAP são duas abordagens diferentes de transmissão de dados online. Especificamente, eles definem como as interfaces de programação de aplicações (APIs) são criadas, o que possibilita a comunicação dos dados entre aplicações web. Assinale a alternativa correta em relação ao assunto.
A. Todas as mensagens SOAP são codificadas utilizando a formatação CSV.
B. Quando uma solicitação de dados é enviada a uma API REST, ela sempre é realizada por meio do protocolo de transferência de arquivos FTP (File Transfer Protocol).
C. O SOAP pode ser usado em combinação com vários outros protocolos; no entanto, as únicas ligações definidas no protocolo descrevem como usar SOAP em combinação com os protocolos HTTP e TCP.
D. SOAP é um protocolo baseado em XML para troca de informações em um ambiente distribuído. É utilizado para troca de mensagens entre aplicativos distribuídos pela rede. Estes aplicativos, ou "Web services", possuem uma interface de acesso simples e bem definida.
E. SOAP é um protocolo leve para troca de informações em um ambiente centralizado utilizando o protocolo de transferência de arquivos FTP (File Transfer Protocol).
### Questão 11 (CESPE/CEBRASPE - 2022)
Em um serviço RESTful, todos os métodos são identificados pela mesma URL, sendo cada método acionado por uma porta específica.
C. Certo
E. Errado
---
Gostaria de resolver algum destes exercícios?