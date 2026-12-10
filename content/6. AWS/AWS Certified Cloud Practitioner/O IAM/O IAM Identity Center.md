- É voltada mais pro usuario final
![[1. Engenharia de Software/attachments/0069b0fb-09d1-43a4-b6d4-91cf820b7748/Attachments/Untitled.png]]
![[1. Engenharia de Software/attachments/9fddce71-e0ba-4268-ad85-b7219e4ac954/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/f33fd320-101b-4b17-82ab-7781b4d69dd0/Attachments/Untitled.png|Untitled.png]]
O **AWS IAM Identity Center** (anteriormente conhecido como AWS Single Sign-On - SSO) é um serviço da AWS que facilita a gestão de identidades e o acesso único (single sign-on) para aplicações e recursos em nuvem. Ele é projetado para simplificar a autenticação e o gerenciamento de usuários em múltiplos serviços da AWS e aplicações externas, oferecendo uma experiência de login unificado.
### Principais Características do IAM Identity Center
1. **Autenticação e Autorização Unificada**:
	- **Single Sign-On (SSO)**: Permite que os usuários façam login uma vez e obtenham acesso a várias aplicações e recursos sem precisar fornecer credenciais adicionais.
	- **Acesso Centralizado**: Gerencia o acesso a diferentes contas e aplicações da AWS a partir de um único ponto de administração.
2. **Integração com Diretórios Corporativos**:
	- **Integração com Active Directory**: Suporte para integração com Active Directory (AD) e diretórios corporativos para sincronização de usuários e grupos, simplificando a gestão de identidades e permissões.
	- **Diretórios de Identidade**: Também pode se integrar com outros provedores de identidade SAML (Security Assertion Markup Language) para autenticação e autorização.
3. **Gerenciamento de Acesso Baseado em Funções**:
	- **Funções e Permissões**: Permite atribuir permissões com base em funções específicas, como administrador, desenvolvedor ou analista, oferecendo um controle granular sobre o acesso a recursos da AWS.
	- **Políticas de Permissão**: Configura políticas para definir o que os usuários podem acessar e fazer dentro das contas e serviços da AWS.
4. **Acesso a Aplicações SaaS e Recursos**:
	- **Integração com Aplicações SaaS**: Suporte para integração com aplicações SaaS (Software as a Service) e aplicações empresariais, facilitando o gerenciamento de acesso e autenticação para essas aplicações.
	- **Portais de Acesso**: Fornece portais de acesso personalizados onde os usuários podem visualizar e acessar todos os recursos e aplicações aos quais têm permissão.
5. **Segurança e Compliance**:
	- **Autenticação Multifator (MFA)**: Suporte para MFA para adicionar uma camada extra de segurança na autenticação.
	- **Auditoria e Monitoramento**: Integra-se com serviços de auditoria e monitoramento, como AWS CloudTrail e Amazon CloudWatch, para rastrear e registrar atividades de login e acesso.
### Diferenças Entre IAM Identity Center e AWS IAM
1. **Objetivo e Escopo**:
	- **IAM**: Focado no gerenciamento detalhado de permissões e acesso a recursos da AWS a nível de usuários e serviços. O IAM é usado para criar usuários, grupos e roles, e definir permissões e políticas de acesso específicas.
	- **IAM Identity Center**: Focado em fornecer uma solução de autenticação e autorização centralizada e simplificada, especialmente para acesso único (SSO) e integração com diretórios corporativos e aplicações SaaS.
2. **Gerenciamento de Usuários**:
	- **IAM**: Gerencia identidades e permissões dentro da AWS. Não possui recursos integrados para SSO ou integração com diretórios corporativos externos.
	- **IAM Identity Center**: Facilita a integração com diretórios corporativos existentes e aplicações SaaS, oferecendo uma solução de identidade e acesso mais ampla e centralizada.
3. **Configuração e Usabilidade**:
	- **IAM**: Requer configuração detalhada de permissões e políticas diretamente na AWS. Pode ser complexo para grandes organizações com muitas identidades e permissões.
	- **IAM Identity Center**: Oferece uma interface centralizada e simplificada para gerenciar acesso a múltiplos serviços e aplicações, melhorando a experiência do usuário final e a administração.
4. **Integração com Diretórios**:
	- **IAM**: Não suporta integração direta com diretórios corporativos.
	- **IAM Identity Center**: Suporta integração com Active Directory e outros diretórios, facilitando a sincronização de usuários e grupos e o gerenciamento de identidade centralizado.
### Casos de Uso
- **IAM**: Ideal para gerenciamento detalhado de permissões para recursos da AWS, controle de acesso a nível de serviço e autenticação de serviços e aplicações internas.
- **IAM Identity Center**: Ideal para fornecer uma experiência de login único e gerenciar o acesso a múltiplos serviços e aplicações, tanto dentro da AWS quanto em aplicações externas.
O IAM Identity Center é uma solução complementar ao IAM tradicional, oferecendo funcionalidades adicionais para facilitar a gestão de identidades e acesso em ambientes mais complexos e diversificados.