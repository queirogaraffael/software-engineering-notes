Encerrar uma instância EC2 significa desligá-la e liberar os recursos associados. Isso pode ajudar a evitar cobranças desnecessárias.
## Passo 1: Acessar o Console da AWS
1. Faça login na sua conta AWS.
2. No menu de serviços, selecione **EC2**.
## Passo 2: Localizar a Instância
1. No painel do EC2, clique em **Instâncias** no menu lateral.
2. Encontre a instância que deseja encerrar na lista.
3. Verifique o **Estado** da instância (Running = Em execução).
## Passo 3: Encerrar a Instância
1. Selecione a instância que deseja encerrar.
2. Clique no botão **Estado da instância**.
3. Escolha a opção **Encerrar instância**.
4. Confirme a ação quando solicitado.
## Passo 4: Verificar o Status
1. A instância mudará para o estado **Encerrando** (Shutting-down).
2. Após alguns minutos, o status mudará para **Encerrado** (Terminated).
## Observações Importantes
- Uma vez encerrada, a instância **não pode ser reiniciada**.
- Todos os dados armazenados no volume **root EBS** (se não marcado como "Manter volume") serão **excluídos**.
- Caso queira apenas desligar temporariamente a instância, use a opção **Parar instância** ao invés de encerrar.
Agora sua instância foi encerrada com sucesso!