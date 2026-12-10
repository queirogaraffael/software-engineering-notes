## 1. Acessando o EC2
No console da AWS, busque por **EC2**. Em seguida, no menu lateral, localize a seção **Rede e segurança** e clique em **Pares de chaves**.
![[1. Engenharia de Software/attachments/7956117e-218a-4e7e-90e6-c2f941f3bd64/Attachments/image.png|image.png]]
## 2. Criando um Par de Chaves
Clique no botão **Criar par de chaves**.
![[1. Engenharia de Software/attachments/36ba2541-a850-409a-a7f8-f359647883b0/Attachments/image.png|image.png]]
Na tela de criação, preencha os seguintes campos:
- **Nome**: Escolha um nome descritivo para sua chave.
- **Tipo de chave**: Selecione entre _RSA_ ou _ED25519_. (Utilizei RSA)
- **Formato do arquivo**: Escolha **.pem** (para OpenSSH) ou **.ppk** (para PuTTY). (Utilizei .pem)
    
	![[1. Engenharia de Software/attachments/06c5e2a2-e2e0-4de7-914b-ed7deec84085/Attachments/image.png|image.png]]
    
Após preencher os campos, clique novamente em **Criar par de chaves**.
## 3. Baixando e Armazenando a Chave
Assim que a chave for gerada, o download do arquivo **ec2-keypair.pem** será iniciado automaticamente.
![[1. Engenharia de Software/attachments/caca0493-0c3f-482f-8472-6f0c69b1f5c2/Attachments/image.png|image.png]]
**IMPORTANTE:** Guarde este arquivo em um local seguro, pois ele será necessário para acessar sua instância EC2.