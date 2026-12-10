![[1. Engenharia de Software/attachments/2bcff9ac-59eb-4a24-a90d-dce517ef23b3/Attachments/image.png|image.png]]
Em redes de computadores, as informações não são enviadas como um fluxo contínuo e único. Em vez disso, dados maiores, como arquivos, e-mails ou vídeos, são divididos em pequenos blocos gerenciáveis chamados **pacotes de dados**.
---
### **Estrutura de um Pacote**
Cada pacote de dados possui uma estrutura bem definida, contendo não apenas uma parte dos dados originais, mas também informações de controle essenciais para sua transmissão pela rede. A estrutura básica é dividida em três partes:
- **Cabeçalho (Header):** É a primeira parte do pacote e contém informações de controle cruciais, como o endereço de origem e de destino (endereços IP e MAC), o número de sequência do pacote e o tipo de protocolo que está sendo usado.
- **Área de Dados (Payload):** É a parte central do pacote e contém o fragmento real dos dados que estão sendo enviados. É o "conteúdo útil" da transmissão.
- **Rodapé (Footer/Trailer):** É a seção final do pacote. Geralmente contém informações para verificação de erros, como um CRC (Cyclic Redundancy Check), para garantir que o pacote não foi corrompido durante a transmissão.
---
### **Overhead (Desperdício)**
O cabeçalho e o rodapé são essenciais para que a rede possa entregar os pacotes corretamente, mas eles não fazem parte dos dados originais do usuário. Essa informação adicional, que "desperdiça" uma parte da capacidade de transmissão da rede, é conhecida como **overhead**.
---
### **Outros Nomes para Pacotes de Dados**
Embora "pacote de dados" seja um termo genérico, na prática, eles recebem nomes específicos dependendo da camada do modelo de rede em que se encontram. Alguns desses nomes são:
- **Quadro (Frame):** Usado na Camada de Enlace (Camada 2), como em redes Ethernet.
- **Datagrama (Datagram):** Geralmente associado à Camada de Rede (Camada 3) com o protocolo IP, ou na Camada de Transporte com o protocolo UDP.
- **Segmento (Segment):** O termo usado para pacotes na Camada de Transporte (Camada 4) quando se utiliza o protocolo TCP.
- **Célula (Cell):** Um tipo de pacote de tamanho fixo, característico de tecnologias como ATM.