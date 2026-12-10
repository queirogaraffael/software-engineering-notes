A Camada de Apresentação é responsável por garantir que os dados enviados pela camada de Aplicação de um sistema possam ser lidos pela camada de Aplicação de outro. Ela atua como um tradutor e formatador de dados.
## Funções Principais
As principais funções da camada de Apresentação são:
1. Formatação, tradução e conversão dos dados.
2. Compressão e descompressão dos dados.
	- **Nota**: Esta função é executada somente se for usado um protocolo nesta camada que efetue esta tarefa.
3. Criptografia.
	- **Nota**: Assim como a compressão, a criptografia só ocorre se for usado um protocolo nesta camada para essa finalidade.
## Protocolos de Criptografia
Embora a criptografia seja uma função da camada de Apresentação, ela pode ser implementada por protocolos que operam em diferentes camadas.
### TLS (Transport Layer Security)
- O TLS é um protocolo para criptografia dos dados da aplicação.
- Seu antecessor é o SSL (Secure Socket Layer), um protocolo obsoleto que não é mais utilizado.
- Muitos ainda chamam, incorretamente, TLS de "SSL"8.
### IPsec
- O IPsec é um protocolo de criptografia que opera na camada 3 (Rede).
- É frequentemente usado por aplicações como VPN.
## A Camada de Apresentação no Modelo TCP/IP
Na pilha TCP/IP, a funcionalidade da camada 6 (Apresentação) é fundida à camada 7 (Aplicação). Por isso, o modelo TCP/IP não possui uma camada de Apresentação separada.