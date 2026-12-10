Virtualização é o processo de criar uma versão virtual — em vez de física — de um recurso computacional. Isso pode incluir um computador, um sistema operacional, um dispositivo de armazenamento ou uma rede.
Na prática, a virtualização permite que um único computador físico (host) execute múltiplos computadores virtuais (guests), compartilhando os recursos do hardware de forma eficiente e isolada. Essa tecnologia é a base da computação em nuvem (_cloud computing_) e revolucionou os data centers modernos.
## Tipos de Virtualização
A virtualização pode ser aplicada a diferentes camadas de um ambiente de TI. Os principais tipos são:
### 1. Virtualização de Máquinas e Servidores
É o tipo mais comum. Permite que um único servidor físico execute várias máquinas virtuais (VMs), cada uma com seu próprio sistema operacional e aplicativos.
- **Exemplo:** Em um único servidor físico robusto, você pode ter uma VM rodando Windows Server para um serviço específico e outra VM rodando Linux para hospedar um site, ambas operando de forma totalmente independente.
### 2. Virtualização de Redes
Cria redes virtuais que são desacopladas da infraestrutura de rede física. Isso permite agrupar e gerenciar recursos de rede, como switches e roteadores, como um único pool de recursos em software.
- **Exemplo:** Criar múltiplas redes lógicas e isoladas para diferentes departamentos de uma empresa, mesmo que todos estejam conectados à mesma rede física. Tecnologias como SDN (Software-Defined Networking) e VLANs são exemplos disso.
### 3. Virtualização de Desktop (VDI)
Essa modalidade separa o ambiente de trabalho do desktop (sistema operacional, aplicativos, arquivos) do dispositivo físico do usuário e o armazena em um servidor central. Os usuários podem acessar seu "desktop" a partir de qualquer lugar ou dispositivo.
- **Exemplo:** Uma empresa pode manter todos os desktops de seus funcionários em um data center, simplificando a segurança, o backup e as atualizações, enquanto os funcionários acessam seu ambiente de trabalho de computadores no escritório, de casa ou de tablets.
### 4. Virtualização de Armazenamento
Consiste em agrupar o armazenamento físico de múltiplos dispositivos de rede em um único dispositivo de armazenamento (ou pool) que é gerenciado a partir de um console central.
- **Exemplo:** Combinar vários discos rígidos (HDs) e SSDs espalhados pela rede em um único volume de armazenamento lógico, que pode ser facilmente particionado, alocado e gerenciado conforme a necessidade, sem que os administradores precisem se preocupar com qual disco físico específico os dados estão.