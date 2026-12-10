![[1. Engenharia de Software/attachments/7bda4a36-3c22-4636-a79c-780fe52b98a7/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/12beccd4-8cfd-48a7-954e-69e3e29aea59/Attachments/image.png|image.png]]
Durante a transmissão de dados em uma rede, diversos problemas podem ocorrer, corrompendo as informações. Para garantir a integridade dos dados, são utilizadas técnicas de detecção de erros, que permitem ao receptor verificar se um pacote foi alterado durante o percurso.
---
### **Técnicas Comuns de Detecção de Erros**
### **Paridade**
O método de paridade adiciona um bit extra, chamado "bit de paridade", ao final de um bloco de dados. O valor desse bit (0 ou 1) é definido para garantir que o número total de bits "1" no conjunto seja sempre par (paridade par) ou sempre ímpar (paridade ímpar). O receptor então recalcula a paridade. Se o resultado for diferente do esperado, um erro foi detectado.
### **Soma de Verificação (Checksum)**
A soma de verificação, ou checksum, é uma técnica onde o transmissor realiza um cálculo matemático sobre os dados do pacote, gerando um valor numérico. Esse valor é anexado ao pacote. O receptor realiza o mesmo cálculo e compara seu resultado com o checksum recebido para verificar a integridade dos dados.
### **CRC (Cyclical Redundancy Check)**
O CRC, ou Verificação de Redundância Cíclica, é um método de detecção de erros mais robusto e amplamente utilizado em redes como Ethernet e Wi-Fi. Ele aplica um polinômio matemático aos dados para gerar uma sequência curta de bits de verificação, que é mais eficaz na detecção de erros comuns de transmissão do que a soma de verificação.
---
### **Tipos de Erros de Transmissão**
Além da corrupção de bits, outros erros podem ocorrer na comunicação em rede.
### **Colisão**
Uma colisão ocorre quando dois ou mais dispositivos em uma mesma rede tentam enviar pacotes exatamente ao mesmo tempo. A sobreposição dos sinais elétricos corrompe ambos os pacotes, exigindo que sejam retransmitidos.
### **Repetição**
Este erro acontece quando o receptor recebe cópias duplicadas do mesmo pacote. Geralmente, isso é causado por um atraso ou perda do pacote de confirmação (ACK), fazendo com que o transmissor reenvie um pacote que já havia sido recebido com sucesso.
_Situação normal: um pacote é enviado e recebido._
_Erro de repetição: o receptor recebe pacotes duplicados._