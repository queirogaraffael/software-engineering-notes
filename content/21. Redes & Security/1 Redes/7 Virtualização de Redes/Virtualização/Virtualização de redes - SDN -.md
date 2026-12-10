![[1. Engenharia de Software/attachments/28b5f8b8-92d6-4c8f-ae2b-f8e47e7cf991/Attachments/image.png|image.png]]
### Virtualização de Redes: SDN e VLAN
A virtualização de redes pode ser categorizada em dois tipos principais:
- **Virtualização Interna:** É a virtualização feita internamente em uma máquina ou servidor.
- **Virtualização Externa:** É a virtualização realizada nos próprios equipamentos de rede, ou seja, de forma externa a um computador ou servidor.
As técnicas de SDN e VLAN são exemplos de virtualização externa.
---
### Técnicas de Virtualização Externa
### **SDN (Software Defined Network)**
SDN, ou Rede Definida por Software, é uma abordagem na qual os equipamentos de rede podem ser reconfigurados e redefinidos por software para criar componentes virtuais.
### **VLAN (Virtual Local Area Network)**
A VLAN, ou Rede Local Virtual, é uma técnica usada para criar múltiplas redes virtuais dentro de um mesmo equipamento físico, como um switch.
Isso permite, por exemplo, que um único switch de 24 portas seja logicamente dividido em dois switches de 12 portas, cada um operando como uma rede separada e distinta, como se fossem dois equipamentos diferentes.
Fisicamente há um único switch, mas logicamente há dois switches, e são acessados como equipamentos distintos.
---
### **Vantagem**
A principal vantagem dessas tecnologias é a **redução de custos**. Um único equipamento compatível pode ser configurado para criar várias redes lógicas, diminuindo a necessidade de se adquirir múltiplos dispositivos de hardware.
  
### **VLAN (Virtual Local Area Network)**
- **O que é:**
    
	Uma VLAN é uma rede lógica criada dentro de uma rede física. Ela permite separar dispositivos na mesma infraestrutura física, como se estivessem em redes diferentes.
    
- **Por que usar:**
	- **Segurança:** isola grupos de dispositivos.
	- **Gerenciamento:** facilita o controle do tráfego de rede.
	- **Performance:** reduz broadcast desnecessário.
- **Exemplo:**
    
	Em uma empresa, você pode ter uma VLAN para o RH, outra para TI e outra para Visitantes, todas usando o mesmo switch físico, mas sem se comunicar diretamente entre si.
    
---
### **NFV (Network Functions Virtualization)**
- **O que é:**
    
	Virtualização das funções de rede tradicionais (roteadores, firewalls, balanceadores de carga) que antes eram feitas por hardware dedicado. Agora essas funções rodam como **softwares em servidores padrão (x86)**.
    
- **Objetivo:**
	- Reduzir custos com hardware.
	- Tornar a rede mais flexível e escalável.
	- Facilitar automação e implantação de novas funções.
- **Exemplos de NFV:**
	- Firewall virtual.
	- IDS/IPS virtual.
	- VPN virtual.
---
### **SDN (Software-Defined Networking)**
- **O que é:**
    
	Arquitetura de rede que **separa o plano de controle (decisões de roteamento)** do **plano de dados (encaminhamento de pacotes)**.
    
- **Como funciona:**
	- Um **controlador central (software)** gerencia toda a rede.
	- Os dispositivos de rede (switches, roteadores) apenas executam as ordens.
- **Benefícios:**
	- Centralização e automação do gerenciamento.
	- Maior agilidade na criação de novas redes e políticas.
	- Uso eficiente dos recursos.
- **Tecnologias relacionadas:**
    
	OpenFlow, ONOS, OpenDaylight.
    
---
**Relação entre eles:**
- VLAN é uma tecnologia **antiga e prática** para segmentação de redes.
- NFV e SDN são **tecnologias modernas** que caminham juntas na virtualização e automação das redes.
- **NFV** virtualiza as funções de rede.
- **SDN** automatiza e gerencia o controle dessas funções.