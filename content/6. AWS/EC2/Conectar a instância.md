  
Após a criação, verifique se a instância está rodando e clique em conectar à instância.
Aqui vai aparecer o IP público( Se não configurar o Elastic IP, todas vez que iniciar a instância o IP vai mudar).
![[1. Engenharia de Software/attachments/12d3a358-a335-40e7-a8eb-e1cb96dd57c4/Attachments/Screenshot_2025-03-21_143252.png]]
Você precisa ir à pasta onde guardou a keypair e executar o comando correspondente no terminal.
![[1. Engenharia de Software/attachments/5b7a161b-ae95-4934-886c-7ffa1e56e277/Attachments/image.png|image.png]]
Após executar o comando, você verá a confirmação da conexão no terminal.
![[1. Engenharia de Software/attachments/0ba487c9-c0d3-47c6-a6ee-78d59f23510f/Attachments/Screenshot_2025-03-21_143940.png]]
---
O endereço que você usava como "localhost" agora deve ser substituído pelo IP da instância. Por exemplo, se antes você acessava `http://localhost:3000`, e o IP da instância for `192.168.1.100`, agora você deve usar `http://192.168.1.100:3000`.