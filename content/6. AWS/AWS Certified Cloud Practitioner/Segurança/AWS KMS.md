- Criptografia
A AWS KMS (Key Management Service) é um serviço da Amazon Web Services que ajuda a proteger dados importantes através de criptografia. Em termos simples, imagina que você tem um cofre e precisa de uma chave para abri-lo. A AWS KMS é como a "empresa" que cria, armazena e gerencia essas chaves para você de forma segura. Essas chaves são usadas para "embaralhar" (criptografar) e "desembaralhar" (descriptografar) seus dados, garantindo que apenas as pessoas autorizadas possam acessá-los de forma legível.
Ela é muito útil para empresas que precisam garantir a privacidade e segurança das informações, especialmente quando estão lidando com grandes volumes de dados sensíveis, como dados de clientes ou transações financeiras.
### Cenário:
Você tem um banco de dados que armazena informações sensíveis dos clientes, como números de cartões de crédito, endereços e senhas. Por razões de segurança, essas informações não podem ser armazenadas "de qualquer jeito" no banco de dados, pois se alguém não autorizado acessar o banco de dados, as informações estariam vulneráveis.
### Como o AWS KMS entra nesse processo?
1. **Criação da chave de criptografia**:  
	Você usa o AWS KMS para criar uma chave de criptografia. Essa chave é como uma senha poderosa, e só pessoas ou sistemas autorizados podem usá-la para criptografar ou descriptografar dados.
2. **Criptografando dados**:  
	Quando um cliente faz uma compra e o número do cartão de crédito é enviado para o sistema, em vez de armazenar o número do cartão de crédito como texto legível, o sistema usa a chave de criptografia do AWS KMS para "embaralhar" essa informação (criptografar). Agora, o número do cartão de crédito fica ilegível, algo como: `l+R56@&fA*2+9%z8D#`.
3. **Armazenando dados criptografados**:  
	O número de cartão de crédito criptografado é armazenado no banco de dados. Mesmo que alguém consiga acessar esse banco de dados, ele não verá a informação verdadeira (o número do cartão), mas sim a versão criptografada.
4. **Descriptografando dados**:  
	Quando um funcionário da empresa precisa ver as informações de um cliente, por exemplo, para processar um pedido, o sistema solicita a chave ao AWS KMS para "desembaralhar" (descriptografar) o número do cartão de crédito e mostrar a informação legível novamente. Mas essa operação de descriptografar só pode ser feita por sistemas que têm permissão para acessar a chave.
### Por que usar o AWS KMS nesse caso?
- **Segurança**: O KMS mantém suas chaves de criptografia seguras, evitando que qualquer pessoa não autorizada consiga acessá-las.
- **Facilidade de uso**: Você não precisa se preocupar em gerenciar as chaves manualmente, o que pode ser complicado. O AWS KMS cuida disso.
- **Controle de acesso**: Você pode controlar quem tem permissão para criptografar e descriptografar dados, garantindo que apenas pessoas ou sistemas confiáveis possam acessar informações sensíveis.
Esse é um exemplo simples, mas ilustra como o AWS KMS pode ajudar a proteger dados confidenciais, tornando mais difícil para hackers ou pessoas não autorizadas acessarem ou roubarem informações valiosas.