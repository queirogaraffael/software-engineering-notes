![[1. Engenharia de Software/attachments/69090d3f-7d71-474b-aab5-05bf316dbc82/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/295fda94-87f9-411f-a039-9b6b9cac5ec8/Attachments/Untitled.png|Untitled.png]]
MFA, ou **Autenticação Multifator** (do inglês _Multi-Factor Authentication_), é uma medida de segurança que requer dois ou mais métodos de verificação independentes para confirmar a identidade de um usuário. Essa abordagem aumenta significativamente a segurança ao dificultar o acesso não autorizado a sistemas e dados, mesmo que uma das formas de verificação seja comprometida.
### Componentes da Autenticação Multifator
1. **Algo que você sabe**:
	- Geralmente uma senha ou PIN. Este é o método mais comum de autenticação e representa o fator baseado em conhecimento.
2. **Algo que você tem**:
	- Pode ser um dispositivo físico, como um token de hardware, um aplicativo de autenticação no smartphone (como Google Authenticator, Authy), ou um cartão de segurança. Este é o fator baseado em posse.
3. **Algo que você é**:
	- Refere-se a características biométricas, como impressões digitais, reconhecimento facial, reconhecimento de voz ou íris. Este é o fator baseado em características inerentes ao usuário.
### Como Funciona a MFA
1. **Primeira Etapa - Login Inicial**:
	- O usuário insere sua senha, que é o primeiro fator de autenticação.
2. **Segunda Etapa - Verificação Adicional**:
	- Após a senha, o usuário deve fornecer uma segunda forma de verificação. Isso pode incluir um código enviado para um dispositivo de confiança, uma confirmação por aplicativo de autenticação, ou uma verificação biométrica.
3. **Acesso Concedido**:
	- Se ambas as formas de verificação forem aprovadas, o usuário ganha acesso ao sistema ou serviço.
### Benefícios da Autenticação Multifator
- **Segurança Aprimorada**: Mesmo que uma senha seja comprometida, o acesso ainda é protegido por um fator adicional de autenticação.
- **Proteção Contra Phishing e Ataques de Força Bruta**: Reduz a eficácia de ataques que visam capturar senhas ou tentar múltiplas combinações de senha.
- **Compliance e Conformidade**: Muitas regulamentações de segurança exigem o uso de MFA para proteger dados sensíveis, tornando-a uma prática necessária para conformidade regulatória.
- **Confiança Adicional**: Aumenta a confiança do usuário final e do provedor de serviço, garantindo que apenas usuários autorizados possam acessar sistemas e dados.
### Casos de Uso Comuns
- **Acesso a Aplicações e Sistemas Empresariais**: Proteção de informações corporativas sensíveis.
- **Serviços Bancários e Financeiros**: Proteção de contas e transações financeiras.
- **Plataformas de Redes Sociais e E-mails**: Prevenção de acesso não autorizado a informações pessoais e contatos.
- **Acesso a Infraestruturas de TI**: Proteção de ambientes de desenvolvimento e produção, especialmente em operações de TI sensíveis.
### Implementação de MFA na AWS
A AWS oferece MFA para proteger o acesso às suas contas e serviços. Os usuários podem configurar MFA para a Console de Gerenciamento da AWS, o AWS CLI e APIs. A AWS suporta diversos dispositivos de MFA, incluindo aplicativos de autenticador, dispositivos de hardware e U2F (Universal 2nd Factor) como YubiKeys.
A implementação de MFA é uma prática recomendada de segurança para proteger contra acesso não autorizado, garantindo que apenas usuários autenticados possam realizar ações críticas nos ambientes AWS.