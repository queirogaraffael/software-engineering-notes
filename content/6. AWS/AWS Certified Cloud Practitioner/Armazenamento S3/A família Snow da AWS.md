![[1. Engenharia de Software/attachments/9bede7f1-244b-4786-8bf9-1c05e3e6e671/Attachments/Untitled.png|Untitled.png]]
O AWS Snow é uma família de dispositivos físicos que facilita a transferência de grandes volumes de dados para a Amazon Web Services (AWS), especialmente quando a transferência de dados pela internet é impraticável devido à largura de banda limitada, altos custos ou longos tempos de transferência. Os dispositivos da família AWS Snow oferecem uma maneira segura e eficiente de migrar dados para a nuvem da AWS.
A família AWS Snow é composta por três principais serviços:
1. **AWS Snowcone**:
	- **Descrição**: O AWS Snowcone é o menor e mais leve dispositivo da família Snow, pesando apenas 2,1 kg. Ele é ideal para coleta e processamento de dados em ambientes remotos ou móveis onde o espaço e a conectividade são limitados.
	- **Capacidade**: Até 8 TB de armazenamento utilizável.
	- **Conectividade**: Pode ser alimentado por USB-C e oferece conectividade Wi-Fi para fácil integração com dispositivos móveis e sistemas em campo.
	- **Casos de Uso**: Coleta de dados em locais remotos, processamento de dados em tempo real, e migração de dados para a AWS.
2. **AWS Snowball**:
	- **Descrição**: O AWS Snowball é um dispositivo de armazenamento de alta capacidade, disponível em duas variantes: Snowball Edge Storage Optimized e Snowball Edge Compute Optimized. Ele é projetado para transferências de dados de médio a grande porte e também oferece capacidades de computação para processamento de dados em campo.
	- **Capacidade**: Até 80 TB de armazenamento utilizável para o modelo Storage Optimized e até 42 TB para o modelo Compute Optimized.
	- **Funcionalidades Adicionais**: Além de armazenamento, o Snowball Edge Compute Optimized oferece recursos de computação, incluindo integração com o AWS Lambda e capacidade de rodar AMIs (Amazon Machine Images) do EC2.
	- **Casos de Uso**: Migração de dados em massa, processamento de dados em locais remotos, coleta e análise de dados de sensores e dispositivos IoT.
3. **AWS Snowmobile**:
	- **Descrição**: O AWS Snowmobile é um data center móvel em forma de contêiner de transporte, utilizado para transferir enormes volumes de dados para a AWS, geralmente da ordem de exabytes.
	- **Capacidade**: Até 100 PB por Snowmobile.
	- **Casos de Uso**: Migração de data centers inteiros, arquivamento de grandes volumes de dados, e transferência de dados para conformidade ou recuperação de desastres.
### Benefícios da Família AWS Snow
1. **Alta Capacidade de Transferência**:
	- Permite a movimentação de petabytes a exabytes de dados, superando as limitações de largura de banda da internet.
2. **Segurança**:
	- Os dispositivos Snow são projetados com segurança em mente, oferecendo criptografia de dados em repouso e em trânsito. As chaves de criptografia são gerenciadas pelo AWS Key Management Service (KMS) e não são armazenadas nos dispositivos.
3. **Portabilidade e Flexibilidade**:
	- Os dispositivos Snow são resistentes e projetados para suportar condições de transporte e ambientes adversos, permitindo a coleta de dados em locais remotos ou desafiadores.
4. **Economia de Tempo e Custos**:
	- Reduz o tempo necessário para transferir grandes volumes de dados, que poderia levar semanas ou meses via internet, e diminui os custos associados a transferências de dados de alta largura de banda.
### Considerações
- **Logística**: O envio e o recebimento de dispositivos Snow podem envolver planejamento logístico, especialmente para regiões remotas ou de difícil acesso.
- **Segurança Física**: Embora os dispositivos sejam seguros, a responsabilidade pela segurança física durante o transporte e a operação cabe ao cliente.
- **Prazos**: Planejamento é essencial, pois a disponibilidade dos dispositivos e o tempo de transferência podem variar.
Os dispositivos AWS Snow são uma solução eficiente para a transferência segura e rápida de grandes volumes de dados para a AWS, atendendo a uma ampla gama de casos de uso, desde migração de data centers até coleta de dados em campo.