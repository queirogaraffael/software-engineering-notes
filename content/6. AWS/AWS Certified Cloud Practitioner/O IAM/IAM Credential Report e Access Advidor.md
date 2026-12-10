![[1. Engenharia de Software/attachments/eb67717c-1bde-4c6c-acc8-78954f66e8bd/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/9ca96754-32cf-47f6-9002-2354394ca72d/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/75c4b640-eab9-48ad-86d5-0a39b23fc206/Attachments/Untitled.png|Untitled.png]]
O **IAM Credential Report** e o **IAM Access Advisor** são ferramentas oferecidas pelo AWS Identity and Access Management (IAM) para ajudar a gerenciar e auditar o uso de credenciais e permissões em sua conta AWS.
## IAM Credential Report
### O que é?
O IAM Credential Report é um relatório que fornece informações detalhadas sobre o status de segurança das credenciais de todos os usuários IAM em sua conta AWS. Ele inclui informações como:
- Data da última utilização da senha
- Data da última utilização das chaves de acesso
- Data da criação das credenciais
- Status de MFA (Autenticação Multi-Fator) configurado ou não
- Se a senha de console é definida
- Muito mais
### Como Gerar um Credential Report
Você pode gerar um IAM Credential Report através do Console de Gerenciamento da AWS, AWS CLI, ou SDKs.
### Via Console da AWS
1. Acesse o [IAM Dashboard](https://console.aws.amazon.com/iam/).
2. No painel esquerdo, selecione **Relatório de credenciais**.
3. Clique em **Download do relatório** para baixar um relatório CSV com as informações.
### Via AWS CLI
```bash
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d > credential-report.csv
```
### Uso
O IAM Credential Report é útil para auditar a segurança das credenciais em sua conta, identificando práticas inseguras como o uso de senhas fracas ou chaves de acesso não utilizadas, e verificando se a MFA está habilitada para usuários críticos.
## IAM Access Advisor
### O que é?
O IAM Access Advisor fornece informações sobre o uso dos serviços da AWS pelos usuários IAM e funções. Ele mostra quais permissões de serviço foram concedidas a um usuário ou função e se esses serviços foram utilizados recentemente. Isso ajuda a identificar permissões desnecessárias ou excessivas que podem ser removidas para seguir o princípio do menor privilégio.
### Como Acessar o IAM Access Advisor
### Via Console da AWS
1. Acesse o [IAM Dashboard](https://console.aws.amazon.com/iam/).
2. Selecione **Usuários** ou **Funções** no painel esquerdo.
3. Clique no nome de um usuário ou função para abrir sua página de detalhes.
4. Vá para a guia **Access Advisor** para ver uma lista de serviços e o último acesso registrado para cada serviço.
### Via AWS CLI
Atualmente, o Access Advisor não possui comandos diretos na AWS CLI, mas você pode usar o AWS CloudTrail para verificar logs de atividades para usuários e funções.
### Uso
O IAM Access Advisor é útil para:
1. **Auditar**: Identificar permissões que nunca foram utilizadas e podem ser removidas para minimizar riscos de segurança.
2. **Analisar**: Verificar o uso de serviços para ajustar políticas de IAM e implementar o princípio do menor privilégio.
3. **Manutenção**: Manter a conformidade e reduzir a superfície de ataque removendo permissões não utilizadas.
## Conclusão
O IAM Credential Report e o IAM Access Advisor são ferramentas valiosas para gerenciar e auditar a segurança das credenciais e permissões em sua conta AWS. Eles ajudam a garantir que as melhores práticas de segurança sejam seguidas, como o uso de MFA, a rotação de credenciais, e a concessão de apenas as permissões necessárias para cada usuário ou função.