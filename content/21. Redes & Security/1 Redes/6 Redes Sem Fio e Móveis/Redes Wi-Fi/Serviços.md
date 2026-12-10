Para que uma rede sem fio funcione de maneira segura e eficiente, o padrão IEEE 802.11 define um conjunto de serviços. Eles são divididos em duas categorias principais: **Serviços de Estação**, que se concentram no cliente (seu notebook ou smartphone), e **Serviços de Distribuição**, que gerenciam como os dados se movem pela rede, especialmente em ambientes com múltiplos pontos de acesso.
---
## Serviços de Estação
Esses serviços são fundamentais para garantir que apenas usuários legítimos acessem a rede e que seus dados permaneçam confidenciais.
### Authenticação (Authentication)
É o primeiro passo para se conectar a uma rede Wi-Fi. Antes que qualquer dado possa ser trocado, a estação (seu dispositivo) precisa provar sua identidade para o ponto de acesso (roteador). Este processo valida as credenciais do usuário, como uma senha (chave WPA2/WPA3), para confirmar que ele tem permissão para entrar na rede.
### Desautenticação (Deauthentication)
É o processo que encerra uma conexão autenticada. Isso pode ocorrer quando um usuário se desconecta manualmente da rede ou quando o ponto de acesso força a desconexão por motivos de segurança ou administrativos.
### Privacidade (Privacy)
Este serviço é responsável por proteger os dados transmitidos contra interceptação. A privacidade é alcançada através da **criptografia**, que codifica as informações para que apenas o remetente e o destinatário possam lê-las. Padrões como WPA2 e WPA3 utilizam algoritmos de criptografia robustos (como o AES) para garantir a confidencialidade da comunicação.
---
## Serviços de Distribuição
Esses serviços gerenciam a conexão lógica de uma estação com a rede e sua mobilidade entre diferentes pontos de acesso.
### Associação (Association)
Após a **autenticação** ser bem-sucedida, o processo de associação ocorre. É aqui que o dispositivo do cliente (estação) se registra formalmente com um ponto de acesso específico. O ponto de acesso aloca recursos e estabelece um mapeamento lógico para que o dispositivo possa começar a enviar e receber dados através dele. Em resumo:
- **Autenticação:** "Quem é você?" (Verifica a identidade).
- **Associação:** "Ok, você pode entrar. Vou te conectar à rede." (Estabelece a conexão).
### Desassociação (Disassociation)
Este é o serviço usado para encerrar uma conexão associada. Semelhante à desautenticação, pode ser iniciado pelo cliente ao se desconectar ou pelo ponto de acesso. Interrompe a capacidade do dispositivo de enviar dados pela rede através daquele AP.
### Reassociação (Reassociation)
Fundamental para o _roaming_ em redes com múltiplos pontos de acesso (como em um escritório grande ou campus). Quando um usuário se move e o sinal de seu ponto de acesso atual enfraquece, a reassociação permite que o dispositivo se conecte a um novo ponto de acesso com sinal mais forte sem precisar passar por todo o processo de autenticação novamente. Isso garante uma transição suave e sem perda de conexão.
### Distribuição (Distribution)
É o serviço principal que permite a movimentação de dados dentro da rede. Quando um dispositivo envia dados, o serviço de distribuição determina para onde eles devem ir. Isso inclui encaminhar os dados para outro dispositivo na mesma rede sem fio, para a rede cabeada (Ethernet) ou para a internet. Em redes com múltiplos APs (modo ESS), é o serviço de distribuição que encaminha os dados de um AP para o outro, permitindo a comunicação entre clientes conectados a diferentes pontos de acesso.