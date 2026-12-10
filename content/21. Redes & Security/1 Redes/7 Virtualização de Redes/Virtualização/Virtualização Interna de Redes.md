![[1. Engenharia de Software/attachments/52c6489e-fda5-47f7-bc15-2e724eb28a11/Attachments/image.png|image.png]]
A virtualização interna de redes é uma capacidade fundamental dos ambientes virtualizados que permite a criação de redes lógicas e funcionais **dentro de um único computador ou servidor físico (host)**.
Essa funcionalidade é gerenciada pelo **Hypervisor**, o software de virtualização que opera diretamente sobre o hardware.
## Arquitetura e Funcionamento
A estrutura da virtualização interna permite que Múltiplas Máquinas Virtuais (VMs), rodando no mesmo hardware, possam ser conectadas a redes diferentes e isoladas umas das outras.
Analisando a arquitetura do diagrama:
1. **Hardware:** A base física do servidor, contendo CPU, memória e as placas de rede físicas que o conectam ao mundo exterior.
2. **Hypervisor:** A camada de software (como VMware ESXi, Microsoft Hyper-V, KVM) que gerencia o hardware. O Hypervisor cria "switches virtuais" internos, que funcionam de forma semelhante a switches físicos, mas em software.
3. **Máquinas Virtuais (VMs):** Cada VM possui sua própria "placa de rede virtual", que é conectada a um dos switches virtuais criados pelo Hypervisor.
No exemplo da imagem, temos:
- **VM 1:** Conectada à **rede 1**.
- **VM 2:** Conectada à **rede 2**.
Mesmo estando no mesmo hardware, essas duas VMs estão em redes logicamente separadas.
### Principais Vantagens
- **Isolamento e Segurança:** VMs em redes virtuais diferentes não podem se comunicar diretamente, garantindo um alto nível de segurança e isolamento. Para que a VM 1 se comunique com a VM 2, o tráfego precisaria ser roteado, seja por um roteador físico externo ou por uma VM especializada que funcione como um roteador virtual.
- **Velocidade:** A comunicação entre VMs que estão na _mesma_ rede virtual é extremamente rápida, pois o tráfego de dados ocorre totalmente dentro da memória do host, sem precisar passar por cabos ou equipamentos de rede físicos.
- **Flexibilidade:** Permite a criação rápida de topologias de rede complexas para laboratórios, testes e desenvolvimento, tudo dentro de uma única máquina física.