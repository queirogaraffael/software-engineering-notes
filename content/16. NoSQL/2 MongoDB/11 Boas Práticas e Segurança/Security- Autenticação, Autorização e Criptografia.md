## 1. Autenticação (Authentication) - "Quem é você?"
Mecanismos suportados para verificar a identidade de um usuário ou serviço:
- **SCRAM (Salted Challenge Response Authentication Mechanism):**
	- Padrão desde o MongoDB 3.0 (SCRAM-SHA-1 e SCRAM-SHA-256).
	- Baseado em usuário e senha.
	- _Connection string:_ `mongodb://user:senha@host/db?authSource=admin`
- **x.509 Certificate Authentication:**
	- Utiliza um certificado TLS/SSL em vez de senha.
	- Comum em ambientes corporativos que possuem PKI (Public Key Infrastructure).
	- _Connection string:_ `mongodb://host/db?tls=true&tlsCertificateKeyFile=...&authMechanism=MONGODB-X509`
- **LDAP (MongoDB Enterprise apenas):**
	- Integração com Active Directory ou serviços LDAP corporativos.
- **Kerberos (MongoDB Enterprise apenas):**
	- Permite autenticação Single Sign-On (SSO) via Kerberos (GSSAPI).
## 2. Autorização (Authorization) - "O que você pode fazer?"
O MongoDB utiliza o modelo **RBAC (Role-Based Access Control)**. Um usuário recebe um ou mais _roles_ (papéis), e cada _role_ possui privilégios que definem ações permitidas em recursos específicos.
### Built-in Roles mais cobrados na certificação:
|   |   |   |
|---|---|---|
|**Categoria**|**Role**|**Descrição**|
|**Database Roles**|`read`|Permite leitura de dados em 1 database específico.|
||`readWrite`|Permite leitura e escrita de dados em 1 database específico.|
||`dbAdmin`|Administração de 1 database (gerenciamento de índices, estatísticas).|
||`userAdmin`|Permite criar e gerenciar usuários e roles em 1 database específico.|
||`dbOwner`|Combinação total de `readWrite` + `dbAdmin` + `userAdmin` no banco.|
|**Cluster Roles**|`clusterAdmin`|Administração total do cluster (Replica Set, Sharding, shutdown).|
||`clusterMonitor`|Acesso em modo leitura para métricas e monitoramento do cluster.|
||`hostManager`|Gerenciamento e monitoramento das instâncias do servidor.|
|**All-Database**|`readAnyDatabase`|Leitura em todos os bancos de dados do cluster.|
||`readWriteAnyDatabase`|Leitura e escrita em todos os bancos de dados do cluster.|
||`dbAdminAnyDatabase`|Administração em todos os bancos de dados do cluster.|
||`userAdminAnyDatabase`|Gerenciar usuários em todos os bancos de dados do cluster.|
|**Super Roles**|`root`|Acesso total a todos os recursos do cluster (Superuser). Evite em produção.|

> **Dica de Prova:** `dbOwner` é exatamente a soma de `readWrite` + `dbAdmin` + `userAdmin`. Para conexões de aplicação, utilize sempre o princípio do menor privilégio aplicando `readWrite`. Para ferramentas de backup, utilize o built-in role `backup`.
### Comandos essenciais no `mongosh`
Para habilitar a autorização no arquivo de configuração do MongoDB (`mongod.conf`):
```
security:
  authorization: enabled
```
Criação e gerenciamento de usuários:
```
// Acessando a base onde o usuário será criado
use minhaDatabase
// Criando usuário com permissões de leitura e escrita
db.createUser({
  user: "appUser",
  pwd: "senhaSeguraExemplo",
  roles: [
    { role: "readWrite", db: "minhaDatabase" }
  ]
})
// Criando um usuário administrador global no banco admin
use admin
db.createUser({
  user: "adminGlobal",
  pwd: "outraSenhaSegura",
  roles: [
    { role: "userAdminAnyDatabase", db: "admin" }
  ]
})
// Comandos de consulta e manutenção
db.getUsers() // Lista usuários da base atual
db.changeUserPassword("appUser", "novaSenhaSegura") // Altera senha
db.dropUser("appUser") // Remove o usuário
```
## 3. Criptografia em Trânsito (TLS/SSL)
O TLS protege as informações trafegadas entre o cliente (aplicação) e o servidor MongoDB contra interceptações.
- No **MongoDB Atlas**, o TLS é obrigatório e habilitado por padrão, não sendo possível desativá-lo.
- _Connection string_ padrão para TLS: `mongodb://user:pwd@host/db?tls=true` (o parâmetro legado `ssl=true` possui o mesmo efeito).
### Configuração no Spring Boot (`application.yml`)
```
spring:
  data:
    mongodb:
      uri: mongodb://user:pwd@host/db?tls=true
```
### Opções adicionais de TLS na Connection String
- `tlsInsecure=true`: Desabilita a validação do certificado (nunca utilize em ambientes produtivos).
- `tlsCAFile=/caminho/ca.pem`: Define um certificado de autoridade certificadora (CA) customizado.
- `tlsCertificateKeyFile=/caminho/client.pem`: Aponta para o certificado do cliente (necessário para autenticação x.509).
## 4. Criptografia em Repouso (Encryption at Rest)
Garante que os arquivos armazenados fisicamente no disco fiquem criptografados.
- **WiredTiger Encryption:** Recurso exclusivo do MongoDB Enterprise. A criptografia ocorre diretamente no storage engine de forma transparente para a aplicação.
- **Atlas Encryption:** Habilitado por padrão em todas as instâncias do Atlas. Suporta o gerenciamento de chaves pelo cliente (**Customer-Managed Keys**) através de serviços como AWS KMS, Azure Key Vault ou GCP KMS.
## 5. Client-Side Field Level Encryption (CSFLE)
Disponível a partir do MongoDB 4.2, permite criptografar campos específicos no lado do **cliente** antes que os dados sejam enviados pela rede.
1. A aplicação define quais campos devem ser protegidos por meio de um schema estruturado.
2. O driver oficial do MongoDB criptografa os dados antes de trafegar.
3. O servidor MongoDB armazena e processa o dado já criptografado (em formato binário BSON).
4. O driver realiza a descriptografia automaticamente ao recuperar o registro.

> **Nota:** Com o CSFLE, nem mesmo o administrador do banco de dados (DBA) ou um atacante com acesso físico aos arquivos do servidor consegue visualizar as informações em formato limpo. É indicado para dados estritamente sensíveis como CPFs, tokens de pagamento e dados médicos.
## 6. Segurança no MongoDB Atlas
- **IP Allowlist:** Lista de controle que restringe o acesso ao cluster apenas a IPs ou blocos CIDR autorizados. A configuração `0.0.0.0/0` expõe o banco para qualquer IP público e deve ser evitada em produção.
- **VPC Peering:** Cria uma rota de conexão privada entre a infraestrutura de rede da sua aplicação (AWS, GCP ou Azure) e a rede do Atlas, eliminando a necessidade de tráfego pela internet pública.
- **Private Endpoints:** Utiliza tecnologias como AWS PrivateLink ou Azure Private Link para expor o banco de forma privada e direta dentro da sua estrutura, oferecendo isolamento superior ao VPC Peering.
- **Database Auditing:** Registra logs detalhados com informações de quem executou cada operação e quando ela ocorreu. Funcionalidade disponível em clusters M10 ou superiores.