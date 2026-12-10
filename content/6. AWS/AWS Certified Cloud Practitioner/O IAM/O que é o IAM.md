![[1. Engenharia de Software/attachments/464dfac1-1ce7-4a3f-99b4-1f3de2f90ff5/Attachments/Untitled.png|Untitled.png]]
O **AWS Identity and Access Management (IAM)** é um serviço da Amazon Web Services (AWS) que permite gerenciar o acesso e as permissões dos usuários aos recursos da AWS. Com o IAM, você pode controlar quem pode acessar quais recursos e com que permissões, garantindo que a segurança e o acesso aos recursos sejam adequados para suas necessidades.
### Principais Componentes do IAM
1. **Usuários**:
	- **Definição**: Representam identidades individuais que podem acessar a AWS, como funcionários, aplicações ou sistemas.
	- **Credenciais**: Cada usuário pode ter credenciais de acesso, como senhas, chaves de acesso (Access Keys) para AWS CLI e SDKs, ou autenticação multifator (MFA).
2. **Grupos**:
	- **Definição**: Coleções de usuários. Grupos permitem aplicar permissões a vários usuários simultaneamente.
	- **Uso**: Facilita a gestão de permissões ao associar um grupo de permissões a todos os membros do grupo.
3. **Roles**:
	- **Definição**: Identidades com permissões associadas que podem ser assumidas por usuários, grupos ou serviços AWS.
	- **Uso**: Permitem que os serviços da AWS (como EC2, Lambda) acessem outros recursos da AWS de forma segura. Também são usados para delegar permissões temporárias a usuários externos ou sistemas.
4. **Políticas**:
	- **Definição**: Documentos JSON que definem permissões de acesso. As políticas especificam quais ações são permitidas ou negadas para recursos específicos.
	- **Tipos**:
		- **Políticas de Permissão**: Controlam o que um usuário ou serviço pode fazer.
		- **Políticas de Condição**: Adicionam condições específicas às permissões.
		- **Políticas de Grupo e Role**: Aplicadas a grupos ou roles para conceder permissões coletivas.
5. **Permissões**:
	- **Definição**: Determinam quais ações um usuário ou serviço pode realizar em recursos da AWS. As permissões são concedidas através de políticas anexadas a usuários, grupos ou roles.
6. **Autenticação Multifator (MFA)**:
	- **Definição**: Adiciona uma camada adicional de segurança ao exigir uma segunda forma de verificação além da senha, como um código gerado por um dispositivo MFA.
### Principais Funcionalidades do IAM
1. **Controle de Acesso Granular**:
	- Permite definir permissões detalhadas para recursos e ações específicas na AWS, oferecendo um controle preciso sobre quem pode acessar o quê e de que maneira.
2. **Gerenciamento de Identidades**:
	- Criação e gerenciamento de identidades (usuários e grupos), atribuindo permissões e configurando acesso conforme necessário.
3. **Segurança e Conformidade**:
	- Suporte para práticas de segurança recomendadas, como MFA, e auditoria de acesso através do AWS CloudTrail para monitorar e registrar atividades.
4. **Delegação de Acesso**:
	- Uso de roles para conceder permissões temporárias e delegar acesso a serviços da AWS ou identidades externas, como parceiros e clientes.
5. **Integração com Outros Serviços AWS**:
	- Trabalha em conjunto com outros serviços AWS para gerenciar acessos e permissões, como Amazon S3, Amazon EC2, Amazon RDS, entre outros.
### Casos de Uso Comuns
- **Gerenciamento de Acesso a Recursos**: Controlar quem pode acessar e gerenciar recursos específicos na AWS.
- **Segurança de Aplicações**: Garantir que aplicações e serviços da AWS tenham permissões mínimas necessárias para operar.
- **Compliance e Auditoria**: Monitorar e auditar acessos e alterações para atender a requisitos de conformidade e segurança.
O IAM é um componente fundamental para a segurança e gerenciamento eficiente dos recursos na AWS, permitindo que você controle o acesso e proteja suas informações e infraestrutura na nuvem.