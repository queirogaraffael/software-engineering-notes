Os princípios da segurança da informação formam a base para a proteção de dados e sistemas. O modelo mais conhecido é a **Tríade CIA** (Confidentiality, Integrity, Availability), ou **CID** em português (Confidencialidade, Integridade, Disponibilidade), ao qual outros princípios foram adicionados posteriormente.
---
### **Confidencialidade**
O objetivo da confidencialidade é garantir que apenas pessoas autorizadas tenham acesso à informação.
- **Exemplos de Comprometimento:**
	- Roubo ou furto de um celular ou laptop.
	- Um e-mail enviado para a pessoa errada.
	- A leitura de um documento por uma pessoa não autorizada.
	- Captura de pacotes de dados da rede.
- **Formas de Mitigação:**
	- Criptografia.
	- Autenticação de dois passos (2FA).
	- Biometria.
	- Uso de um computador sem conexão com qualquer tipo de rede (_air-gapped_), em conjunto com outras medidas de proteção.
---
### **Integridade**
Este princípio busca garantir que a informação não seja adulterada.
- **Formas de Mitigação:**
	- Soma de verificação (_checksum_) e CRC.
---
### **Disponibilidade**
A disponibilidade visa garantir que a infraestrutura esteja acessível e operacional sempre que houver demanda.
- **Exemplos de Comprometimento:**
	- Ataques do tipo DDoS (Negação de Serviço Distribuída).
	- Falha de hardware.
- **Formas de Mitigação:**
	- Firewall.
	- Sistema de Detecção de Intrusos (IDS).
	- Manutenção preventiva da infraestrutura de hardware e software.
---
### **Autenticação e Autorização**
Este princípio é um desdobramento da Confidencialidade.
- **Autenticação:** Também conhecida como identificação, é o processo de verificar as credenciais de um usuário, como login e senha.
- **Autorização:** Refere-se aos privilégios de acesso que uma identidade já autenticada possui.
- **Exemplo de Comprometimento:** Roubo de credenciais (login e senha)22.
- **Formas de Mitigação:**
	- Autenticação de dois passos (2FA).
	- Biometria.
---
### **Autenticidade**
O objetivo é garantir que o autor da informação é quem ele diz ser.
- **Exemplos de Comprometimento:**
	- Falsidade ideológica.
	- Golpes (_scams_) onde o remetente se passa por uma empresa conhecida.
- **Formas de Mitigação:**
	- Reconhecimento de firma.
	- Certificado digital.
---
### **Conformidade**
Estar de acordo com as políticas e normas de segurança da organização, bem como com a legislação vigente.
---
### **Irretratabilidade (Não Repúdio)**
É a característica que impede que um ato jurídico seja desmentido, revogado ou desfeito, seja por imposição da lei ou por acordo entre as partes.
---
### **Privacidade**
Este princípio busca garantir que as informações sejam usadas apenas pelo seu destinatário original e exclusivamente para os fins propostos.
- **Exemplos de Comprometimento:**
	- Venda ou disponibilização de dados pessoais a terceiros.
	- Envio de e-mails não solicitados (spam).
- **Formas de Mitigação:**
	- Legislação que descreva e proíba o uso não autorizado da informação.