![[1. Engenharia de Software/attachments/69b4371a-8f95-4c4d-a6a8-6043fbb3e5bd/Attachments/image.png|image.png]]
A virtualização de máquinas é uma tecnologia que permite a criação e o gerenciamento de múltiplas máquinas virtuais (VMs) em um único hardware físico. O componente de software responsável por essa tarefa é o **Hypervisor**, também conhecido como **VMM (Virtual Machine Monitor, ou monitor de máquina virtual)**. Existem dois tipos principais de hypervisors.
---
### **Hypervisor Tipo 1 ("bare metal")**
![[1. Engenharia de Software/attachments/48b4a4f8-88f9-400f-8973-5c70356d9757/Attachments/image.png|image.png]]
O Hypervisor Tipo 1 é essencialmente um sistema operacional leve que é instalado e executado diretamente sobre o hardware do servidor. As máquinas virtuais são então criadas e gerenciadas sobre ele. Este é o tipo de virtualização utilizado em _data centers_.
- **Exemplos:** VMware ESXi, VMware vSphere, Microsoft Hyper-V, KVM, Xen hypervisor, Oracle VM e Citrix Hypervisor.
Em ambientes de _data center_, é comum que um Hypervisor Tipo 1 opere em um _cluster_ de várias máquinas físicas, gerenciando um grande conjunto de máquinas virtuais de forma centralizada, o que aumenta a flexibilidade e a resiliência do sistema.
---
### **Hypervisor Tipo 2 ("hosted")**
![[1. Engenharia de Software/attachments/37590502-8ddc-4ad2-bc73-c0587517e362/Attachments/image.png|image.png]]
O Hypervisor Tipo 2 funciona como um programa que é instalado dentro de um sistema operacional já existente (como Windows, macOS ou Linux). As máquinas virtuais são executadas dentro deste programa, que por sua vez roda sobre o sistema operacional principal. Este é o tipo mais utilizado por usuários finais para rodar diferentes sistemas operacionais em seus computadores pessoais.
- **Exemplos:** Oracle VM VirtualBox, VMware Workstation Pro e VMware Fusion.
---
### **Vantagens e Desvantagens da Virtualização**
### **Vantagens**
- Reduz despesas com infraestrutura de hardware.
- Reduz o custo de energia elétrica.
- Simplifica o gerenciamento de _data centers_.
- Minimiza o tempo de inatividade dos sistemas (_downtime_).
- Fornece isolamento de falhas e de segurança no nível do hardware.
### **Desvantagem**
- **Desempenho:** A camada de virtualização introduz uma sobrecarga (_overhead_) que pode impactar o desempenho em comparação com a execução direta no hardware.