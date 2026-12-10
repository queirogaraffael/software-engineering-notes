## **1. AWS Account e AWS Service/Console**
### **Conta Pessoal (Personal)**
- **Free Tier**: A AWS oferece um nível gratuito chamado **Free Tier**, que permite usar alguns serviços da AWS sem custo por um período limitado (geralmente 12 meses).
- **Usuário Root**: Quando você cria uma conta AWS, o primeiro usuário é o **usuário root**. Esse usuário tem acesso irrestrito a todos os serviços e recursos da conta.
	- **Cuidado**: O usuário root deve ser usado apenas para tarefas administrativas críticas, como criar outros usuários ou configurar permissões. Para tarefas diárias, é recomendável usar usuários do IAM.
### **Conta Empresarial (Business)**
- **Usuários e Senhas**: Em contas empresariais, é comum criar usuários específicos para cada funcionário ou departamento usando o **IAM (Identity and Access Management)**.
- **Permissões**: As permissões são configuradas de acordo com as necessidades de cada  
	usuário ou departamento, garantindo que eles tenham acesso apenas aos  
	recursos necessários para suas tarefas.
- **Usuário do IAM**: Em vez de usar o usuário root, as contas empresariais utilizam usuários do IAM para tarefas diárias, o que aumenta a segurança e facilita a gestão de acessos.
---
## **2. Tipos de Contas na AWS**
### **Usuário Root**
- **Definição**: O usuário root é o proprietário da conta AWS. Ele tem acesso completo a todos os serviços e recursos.
- **Uso**: Deve ser usado apenas para tarefas que exigem acesso irrestrito, como:
	- Criar usuários do IAM.
	- Alterar configurações de faturamento.
	- Realizar configurações iniciais da conta.
- **Segurança**: Recomenda-se proteger o usuário root com autenticação multifator (MFA) e evitar usá-lo para tarefas cotidianas.
### **Usuário do IAM**
- **Definição**: Usuários criados dentro de uma conta AWS para executar tarefas específicas.
- **Uso**: Ideal para tarefas diárias, como:
	- Desenvolver aplicações.
	- Gerenciar servidores (EC2).
	- Acessar buckets de armazenamento (S3).
- **Vantagens**:
	- Permissões personalizadas: Cada usuário pode ter permissões específicas.
	- Segurança: Reduz o risco de expor o usuário root.
	- Controle: Facilita a gestão de acessos em empresas.
---
## **3. Free Tier da AWS**
### **O que é o Free Tier?**
- **Gratuito**: O Free Tier é um plano gratuito oferecido pela AWS para novos usuários.
- **Objetivo**: Permitir que usuários testem e explorem os serviços da AWS sem custo inicial.
- **Duração**: A maioria dos benefícios do Free Tier dura 12 meses a partir da criação da conta.
### **Para que serve?**
- **Ambiente de Testes**: Ideal para testes e desenvolvimento de aplicações.
- **Aprendizado**: Permite que usuários novos aprendam a usar os serviços da AWS.
- **Protótipos**: Útil para criar protótipos ou projetos pequenos.
### **Serviços Incluídos no Free Tier**
- **EC2 (Elastic Compute Cloud)**:
	- Oferece recursos computacionais, como memória, processamento e placa de rede.
	- **Limitações**: A quantidade de recursos é limitada (baixa), pois o Free Tier é destinado a testes e não a produção.
		- Exemplo: 750 horas por mês de instâncias t2.micro.
- **Outros Serviços**:
	- **S3 (Simple Storage Service)**: Armazenamento de arquivos.
	- **RDS (Relational Database Service)**: Banco de dados gerenciado.
	- **Lambda**: Execução de funções serverless.
	- **E muitos outros**: Consulte a documentação oficial da AWS para a lista completa.
---
## **4. Considerações Finais**
### **Quando usar o Free Tier?**
- Se você é um desenvolvedor individual ou está começando a explorar a AWS.
- Para projetos pequenos, testes ou aprendizado.
- **Atenção**: Após o período de 12 meses ou se exceder os limites do Free Tier, você será cobrado pelos serviços utilizados.
### **Quando migrar para uma conta paga?**
- Quando seu projeto crescer e precisar de mais recursos.
- Para ambientes de produção ou aplicações críticas.
- Se você precisa de suporte técnico premium ou serviços avançados.
### **Dicas de Segurança**
- **Proteja o usuário root**: Use autenticação multifator (MFA) e evite usá-lo para tarefas diárias.
- **Use IAM**: Crie usuários com permissões específicas para cada tarefa.
- **Monitore custos**: Acompanhe o uso dos serviços para evitar cobranças inesperadas.
  
[[Por que é mais recomendável utilizar contas IAM em vez da conta root]]