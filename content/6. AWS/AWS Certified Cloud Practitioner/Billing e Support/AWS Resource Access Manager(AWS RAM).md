![[1. Engenharia de Software/attachments/a932a72f-0d60-4fd9-8b98-42d9285a4274/Attachments/Untitled.png|Untitled.png]]
O **AWS Resource Access Manager (RAM)** é um serviço da Amazon Web Services (AWS) que facilita o compartilhamento de recursos da AWS entre diferentes contas de maneira segura e eficiente. Ele permite que os clientes da AWS compartilhem recursos com outras contas da AWS, dentro ou fora de uma organização, sem a necessidade de duplicar recursos, economizando custos e simplificando a gestão.
### Principais Características do AWS RAM
1. **Compartilhamento de Recursos**:
	- O AWS RAM permite compartilhar uma ampla gama de recursos da AWS, incluindo Amazon VPC subnets, AWS Transit Gateways, licenças de software do AWS License Manager, entre outros. Isso elimina a necessidade de criar recursos duplicados para cada conta que precisa acessá-los.
2. **Segurança e Controle de Acesso**:
	- O acesso aos recursos compartilhados é controlado por meio de permissões detalhadas. Os administradores podem definir quais contas ou usuários podem acessar quais recursos, garantindo segurança e controle.
	- Integra-se com AWS Identity and Access Management (IAM) para gerenciar permissões e políticas de acesso.
3. **Facilidade de Configuração**:
	- O processo de compartilhamento é simplificado e pode ser realizado através do console da AWS, AWS CLI, ou SDKs da AWS. Os administradores podem criar e gerenciar compartilhamentos de recursos com poucos cliques.
4. **Visibilidade e Auditoria**:
	- O AWS RAM oferece ferramentas para monitorar e auditar o uso de recursos compartilhados. Isso inclui visualizar quem tem acesso aos recursos e como eles estão sendo utilizados.
	- Integra-se com o AWS CloudTrail para registrar todas as atividades de compartilhamento de recursos para fins de auditoria e conformidade.
5. **Flexibilidade de Compartilhamento**:
	- Recursos podem ser compartilhados entre contas dentro de uma mesma organização do AWS Organizations ou com contas fora da organização. Isso facilita a colaboração entre diferentes unidades de negócios ou parceiros.
### Benefícios do AWS RAM
1. **Economia de Custos**:
	- Permite o uso eficiente de recursos compartilhados, evitando a necessidade de criar e gerenciar múltiplos recursos idênticos para cada conta. Isso reduz custos operacionais e de infraestrutura.
2. **Simplificação da Gestão de Recursos**:
	- Centraliza a gestão de recursos compartilhados, simplificando a administração e reduzindo a complexidade do gerenciamento de permissões e acessos.
3. **Segurança e Governança**:
	- Oferece controle detalhado sobre o acesso aos recursos compartilhados, garantindo que apenas contas e usuários autorizados possam acessar os recursos. Isso é crucial para manter a segurança e a conformidade em ambientes multi-conta.
4. **Flexibilidade e Escalabilidade**:
	- Permite compartilhar recursos de maneira flexível, suportando tanto estruturas organizacionais simples quanto complexas. Isso é especialmente útil para grandes empresas com múltiplas divisões ou para organizações que colaboram com parceiros externos.
### Exemplos de Uso
1. **Compartilhamento de Redes VPC**:
	- Uma empresa pode usar o AWS RAM para compartilhar sub-redes de VPC com várias contas, facilitando a gestão centralizada de rede e segurança, enquanto permite que equipes diferentes utilizem a infraestrutura de rede de forma eficiente.
2. **Compartilhamento de Gateways de Trânsito**:
	- Permite que diferentes contas compartilhem um AWS Transit Gateway para conectar redes on-premises com a AWS, simplificando a topologia de rede e reduzindo custos de conectividade.
3. **Gerenciamento de Licenças**:
	- O AWS RAM pode ser usado para compartilhar licenças de software gerenciadas pelo AWS License Manager entre contas, garantindo conformidade e uso adequado das licenças adquiridas.
### Conclusão
O AWS Resource Access Manager é uma ferramenta essencial para organizações que desejam compartilhar recursos de forma segura e eficiente entre múltiplas contas da AWS. Ele facilita a colaboração entre diferentes unidades de negócios ou parceiros, ao mesmo tempo que garante segurança, controle e conformidade.