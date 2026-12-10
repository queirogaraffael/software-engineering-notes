A virtualização de armazenamento é o processo de **abstrair o armazenamento lógico do armazenamento físico**. Em outras palavras, ela agrupa múltiplos dispositivos de armazenamento físico (como discos rígidos e SSDs) em um único **pool de armazenamento** que pode ser gerenciado de forma centralizada.
Para os servidores e usuários que acessam esses dados, o armazenamento aparece como um volume simples (por exemplo, uma unidade "D:"), sem que eles precisem saber em qual disco físico ou sistema de armazenamento os dados estão realmente guardados.
## Como Funciona?
A virtualização de armazenamento é implementada por meio de uma camada de software ou de um dispositivo de hardware que intercepta as solicitações de E/S (Entrada/Saída) e as mapeia para os locais físicos apropriados.
Imagine vários discos rígidos espalhados pela rede. A virtualização de armazenamento os "une" em um grande "super disco" virtual. A partir desse super disco, o administrador pode criar volumes (LUNs - Logical Unit Numbers) de qualquer tamanho e atribuí-los a servidores ou usuários conforme a necessidade.
## Principais Benefícios
- **Gerenciamento Simplificado:** Em vez de gerenciar dezenas ou centenas de discos individualmente, os administradores gerenciam um único pool de armazenamento. Tarefas como provisionamento (criar novos volumes), expansão e backup tornam-se muito mais simples.
- **Melhor Utilização dos Recursos:** Evita o desperdício de espaço. Em um ambiente tradicional, um servidor pode ter um disco com 80% de espaço livre, enquanto outro está quase cheio. Com a virtualização, todo o espaço livre está disponível em um pool central para ser usado por quem precisar.
- **Flexibilidade e Escalabilidade:** Adicionar mais capacidade de armazenamento é tão simples quanto adicionar um novo dispositivo ao pool. O espaço adicional fica instantaneamente disponível para ser alocado, sem a necessidade de reconfigurar os servidores que o acessam.
- **Funcionalidades Avançadas:** A camada de virtualização permite a implementação de recursos sofisticados que seriam difíceis ou impossíveis em um ambiente físico, como:
	- **Thin Provisioning:** Aloca espaço de armazenamento para um volume apenas quando os dados são realmente gravados, em vez de reservar todo o espaço no momento da criação.
	- **Snapshots:** Cria "fotos" instantâneas de um volume para fins de backup e recuperação rápida.
	- **Replicação:** Copia dados automaticamente para um local secundário para recuperação de desastres.
	- **Tiering Automático:** Move dados automaticamente entre diferentes tipos de armazenamento (por exemplo, de SSDs rápidos para HDs mais lentos) com base na frequência de acesso, otimizando o custo e o desempenho.
## Tipos de Virtualização de Armazenamento
A virtualização pode ocorrer em diferentes pontos da infraestrutura:
- **Baseada em Host:** O software de virtualização é executado nos próprios servidores que acessam o armazenamento.
- **Baseada em Rede:** Um dispositivo (como um switch de armazenamento inteligente) ou software na rede de armazenamento (SAN - Storage Area Network) gerencia a virtualização.
- **Baseada em Array:** A própria controladora do sistema de armazenamento (o "storage array") realiza a virtualização dos discos que estão dentro dela. Este é um dos tipos mais comuns em ambientes corporativos.