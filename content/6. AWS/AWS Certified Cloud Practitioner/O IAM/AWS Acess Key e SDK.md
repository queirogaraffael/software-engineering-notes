![[1. Engenharia de Software/attachments/e62710ef-fa2a-4907-9910-3cfb64e402b8/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/33f69c1d-e884-4e13-bb01-89640d197264/Attachments/Untitled.png|Untitled.png]]
A AWS Access Key e o AWS SDK são componentes importantes para interagir com os serviços da Amazon Web Services (AWS). Vamos explorar o que são e como utilizá-los.
## AWS Access Key
### O que é?
Uma AWS Access Key é um par de credenciais de segurança que permitem que você se autentique e autorize a execução de ações em serviços AWS programaticamente. O par consiste em:
1. **Access Key ID**: Uma string de identificação pública.
2. **Secret Access Key**: Uma string secreta usada para autenticação.
### Como Criar e Gerenciar AWS Access Keys
1. **Console da AWS**:
	- Vá para o [AWS Management Console](https://aws.amazon.com/console/).
	- Acesse "IAM" (Identity and Access Management).
	- Clique em "Usuários" e selecione o usuário que deseja.
	- Em "Credenciais de Segurança", clique em "Criar chave de acesso".
	- Anote o Access Key ID e o Secret Access Key, pois o Secret Access Key só é mostrado uma vez.
2. **AWS CLI**:  
	Você também pode gerenciar chaves de acesso usando a AWS Command Line Interface (CLI):
    
	```bash
	aws iam create-access-key --user-name NomeDoUsuario
	```
    
### Segurança
- **Não compartilhe suas chaves de acesso** e nunca as inclua em seu código ou repositórios públicos.
- **Use políticas de IAM** para conceder permissões mínimas necessárias para suas chaves.
- **Rode a rotação de chaves regularmente** para manter a segurança.
## AWS SDK
### O que é?
O AWS SDK (Software Development Kit) fornece bibliotecas, exemplos de código, e documentação para ajudar desenvolvedores a criar aplicativos que interagem com os serviços da AWS. Ele está disponível em várias linguagens de programação, incluindo Java, Python, JavaScript, .NET, Ruby, PHP, e mais.
### AWS SDK para Java
O AWS SDK para Java facilita a integração com serviços da AWS, como Amazon S3, Amazon DynamoDB, Amazon EC2, e muitos outros.
### Dependência Maven
Para usar o AWS SDK for Java, você precisa adicionar a dependência correta ao seu projeto Maven. Aqui está um exemplo para o S3:
```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>s3</artifactId>
    <version>2.20.0</version>
</dependency>
```
### Exemplo de Uso: Listar Objetos em um Bucket S3
```java
import software.amazon.awssdk.auth.credentials.ProfileCredentialsProvider;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.ListObjectsRequest;
import software.amazon.awssdk.services.s3.model.ListObjectsResponse;
import software.amazon.awssdk.services.s3.model.S3Object;
public class S3Example {
    public static void main(String[] args) {
        Region region = Region.US_EAST_1;
        S3Client s3 = S3Client.builder()
                              .region(region)
                              .credentialsProvider(ProfileCredentialsProvider.create())
                              .build();
        String bucketName = "meu-bucket-exemplo";
        ListObjectsRequest listObjects = ListObjectsRequest.builder()
                                                           .bucket(bucketName)
                                                           .build();
        ListObjectsResponse res = s3.listObjects(listObjects);
        for (S3Object myValue : res.contents()) {
            System.out.println(myValue.key());
        }
    }
}
```
Neste exemplo:
- `ProfileCredentialsProvider` é usado para obter credenciais de um perfil armazenado localmente.
- `S3Client` é o cliente para interagir com o serviço Amazon S3.
- O método `listObjects` é usado para listar os objetos dentro de um bucket S3.
### Práticas de Segurança com AWS SDK
1. **Nunca armazene suas credenciais diretamente no código**. Use perfis de credenciais ou variáveis de ambiente.
2. **Controle de permissões**: Use políticas de IAM para restringir o acesso apenas ao necessário para sua aplicação.
3. **Gerenciamento de erros**: Implemente práticas de gerenciamento de erros e exceções, especialmente para operações de rede.
## Conclusão
As AWS Access Keys e o AWS SDK são ferramentas essenciais para interagir programaticamente com a AWS. Enquanto as Access Keys fornecem as credenciais necessárias, o SDK facilita o uso de serviços AWS em várias linguagens de programação. Lembre-se de seguir as melhores práticas de segurança ao usar esses recursos.