O processo para criar uma instância EC2 na AWS envolve diversas etapas para garantir que a máquina virtual seja configurada corretamente.
### **1. Iniciando a Criação da Instância**
1. Acesse o **painel da AWS EC2** e clique em **Executar Instâncias**.
    
	![[1. Engenharia de Software/attachments/f6719ae3-8917-47fe-a838-b1e196ec9c69/Attachments/image.png|image.png]]
    
2. Escolha uma **Amazon Machine Image (AMI)**. Neste caso, foi selecionado o **Amazon Linux**.
![[1. Engenharia de Software/attachments/0a8f9ff1-04e6-4359-8e0c-87bcf8a0fc6d/Attachments/image.png|image.png]]
---
### **2. Configuração do Par de Chaves**
Para acessar a instância via SSH, é necessário selecionar ou criar um **par de chaves**:
1. Escolha um **par de chaves existente** ou crie um novo.
![[1. Engenharia de Software/attachments/4a81dd44-67a2-491d-a443-221e5120d66d/Attachments/image.png|image.png]]
---
### **3. Configurações de Rede**
1. Habilite as opções de tráfego externo:
	- ✅ **Permitir tráfego SSH** (0.0.0.0/0)
	- ✅ **Permitir tráfego HTTPS**
	- ✅ **Permitir tráfego HTTP**
        
		![[1. Engenharia de Software/attachments/959f7e38-18db-43c4-8df1-f7c12830b657/Attachments/image.png|image.png]]
        
2. Ative a opção **Atribuir IP Público Automaticamente**.
    
	![[1. Engenharia de Software/attachments/11d6849c-a37b-455b-80d1-ccebc09a65a8/Attachments/image.png|image.png]]
    
---
### **4. Configuração do Grupo de Segurança**
Para acessar aplicações na instância, adicione **regras de grupo de segurança** para liberar as portas:
![[1. Engenharia de Software/attachments/5bb142ac-e5d2-4dc2-9ba5-70aae2776c21/Attachments/image.png|image.png]]
1. Porta **3000** - Para aplicações web em desenvolvimento.
2. Porta **8080** - Para servidores que rodem na instância.
![[1. Engenharia de Software/attachments/f7da0a15-cef8-4ef7-9426-8850661af135/Attachments/image.png|image.png]]
---
### **5. Finalizando a Criação**
Após revisar as configurações, clique em **Executar Instância** para iniciar a máquina virtual.
![[1. Engenharia de Software/attachments/fc2dfb29-404c-436b-be00-eeef6afb920f/Attachments/image.png|image.png]]