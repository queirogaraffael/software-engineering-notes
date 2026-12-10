![[1. Engenharia de Software/attachments/f60ea0de-af50-43be-b421-c911825c5160/Attachments/image.png|image.png]]
Enquanto os switches tradicionais operam na Camada 2 (Link de Dados), existem equipamentos mais avançados que combinam funcionalidades das camadas 2 e 3.
---
### **O Switch Camada 3 (L3)**
Um switch camada 3, também chamado de switch L3 (Layer 3), é um dispositivo que, além de todas as funcionalidades de um switch de camada 2, também possui a capacidade de roteamento, típica da Camada 3 (Rede). Ele pode tomar decisões de encaminhamento de pacotes com base em endereços IP, não apenas em endereços MAC.
### **Uso com VLANs**
A principal aplicação de um switch L3 é realizar o roteamento entre **VLANs (Virtual LANs)**.
Uma VLAN permite segmentar um único switch físico em múltiplos switches virtuais, isolando os grupos de dispositivos em redes lógicas separadas. Por exemplo, um switch de 24 portas pode ser dividido em dois "switches" lógicos de 12 portas, cada um em uma VLAN diferente.
Por padrão, dispositivos em VLANs diferentes não conseguem se comunicar. O switch L3 resolve esse problema ao rotear o tráfego entre as diferentes VLANs de forma interna e em alta velocidade, sem a necessidade de um roteador externo.
---
### **Diferença Principal: Roteador vs. Switch L3**
Embora ambos realizem roteamento, a principal diferença entre um roteador tradicional e um switch L3 está no tipo e na finalidade de suas portas:
- **Roteadores:** São projetados para conectar redes distintas, especialmente uma rede local (LAN) a uma rede externa (WAN), como a internet. Por isso, eles possuem portas específicas para **LAN (interna) e WAN (externa)**.
- **Switches Camada 3:** São projetados para acelerar o roteamento dentro de uma rede local. Portanto, eles **só têm portas LAN**. São ideais para grandes redes corporativas com múltiplas VLANs.