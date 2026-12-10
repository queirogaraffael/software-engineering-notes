Este documento tem como objetivo orientar a instalação do Docker e a verificação da versão e do status do serviço, garantindo que o ambiente esteja configurado corretamente para o uso diário.
---
## 1. Introdução
O Docker é uma plataforma de containers que permite empacotar e executar aplicações de forma isolada e consistente. Antes de iniciar com a utilização do Docker, é necessário instalar a ferramenta e confirmar que ela está funcionando corretamente. Nesta seção, abordaremos os passos para instalar o Docker e verificar sua instalação utilizando os comandos `docker version` e `docker info`.
---
## 2. Instalar Docker
### 2.1. Requisitos de Sistema
- **Sistema Operacional:** O Docker pode ser instalado em diversas distribuições Linux (como Ubuntu, Debian, CentOS), além de sistemas operacionais Windows e macOS.
- **Permissões de Administrador:** É necessário ter permissões de root ou usar `sudo` para executar os comandos de instalação e configuração.
### 2.2. Instalação no Ubuntu (Exemplo)
A seguir, apresentamos um exemplo de instalação do Docker no Ubuntu:
1. **Atualize o gerenciador de pacotes:**
    
	```bash
	sudo apt update
	```
    
2. **Instale os pacotes necessários para permitir o uso de um repositório HTTPS:**
    
	```bash
	sudo apt install apt-transport-https ca-certificates curl software-properties-common
	```
    
3. **Adicione a chave GPG oficial do Docker:**
    
	```bash
	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
	```
    
4. **Adicione o repositório do Docker às fontes do APT:**
    
	```bash
	sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
	```
    
5. **Atualize novamente o gerenciador de pacotes:**
    
	```bash
	sudo apt update
	```
    
6. **Instale o Docker:**
    
	```bash
	sudo apt install docker-ce
	```
    
Após esses passos, o Docker estará instalado no sistema.

> Observação:
> 
> As etapas de instalação podem variar conforme a distribuição e o sistema operacional. Consulte a [documentação oficial do Docker](https://docs.docker.com/engine/install/) para obter instruções específicas para o seu ambiente.
### 2.3. Configuração Pós-Instalação
Após a instalação, é comum executar alguns ajustes, como:
- **Adicionar o usuário ao grupo** `**docker**`**:**
    
	Dessa forma, é possível executar comandos Docker sem precisar utilizar `sudo` em cada operação.
    
	```bash
	sudo usermod -aG docker ${USER}
	```
    
- **Reiniciar a sessão:**
    
	Para que a alteração de grupo tenha efeito, é necessário fazer logout e login novamente ou reiniciar o sistema.
    
---
## 3. Verificar Versão e Status do Serviço
Após a instalação e configuração, é fundamental verificar se o Docker está corretamente instalado e se o serviço está ativo. Dois comandos essenciais para essa verificação são:
### 3.1. Verificar a Versão do Docker
O comando `docker version` exibe as versões do cliente e do servidor (daemon) do Docker, permitindo confirmar que a instalação ocorreu conforme o esperado.
```bash
docker version
```
**Exemplo de saída:**
```
Client: Docker Engine - Community
 Version:           20.10.17
 API version:       1.41
 Go version:        go1.16.15
 Git commit:        100c701
 Built:             Mon Dec 13 10:44:25 2021
 OS/Arch:           linux/amd64
 Context:           default
 Experimental:      false
Server: Docker Engine - Community
 Engine:
  Version:          20.10.17
  API version:      1.41 (minimum version 1.12)
  Go version:       go1.16.15
  Git commit:       100c701
  Built:            Mon Dec 13 10:44:25 2021
  OS/Arch:          linux/amd64
  Experimental:     false
```
Essa saída confirma que tanto o cliente quanto o servidor estão instalados e mostra detalhes importantes como a versão e o commit de build.
### 3.2. Verificar Informações do Serviço Docker
O comando `docker info` fornece uma visão mais detalhada do estado atual do Docker, incluindo informações sobre contêineres, imagens, volumes, redes, e configurações do daemon.
```bash
docker info
```
**Exemplo de informações exibidas:**
- **Containers:** Número de contêineres ativos, parados e removidos.
- **Images:** Quantidade de imagens disponíveis localmente.
- **Storage Driver:** Informações sobre o driver de armazenamento em uso.
- **Network:** Detalhes sobre as redes configuradas.
- **Plugins:** Informações sobre os plugins do Docker.
- **Logs e Debug:** Configurações relativas a logs e recursos de depuração.
Essa verificação é útil para diagnosticar problemas e confirmar que o serviço Docker está funcionando corretamente.
---
## 4. Conclusão
A instalação e configuração inicial do Docker são etapas essenciais para garantir um ambiente estável e produtivo. Ao seguir os passos descritos, você:
- Instala o Docker utilizando os repositórios oficiais e ajusta as configurações necessárias para o uso cotidiano.
- Verifica a versão do Docker para confirmar que o cliente e o servidor foram instalados corretamente.
- Utiliza o comando `docker info` para obter uma visão detalhada do estado do serviço, identificando eventuais problemas e configurando o ambiente conforme suas necessidades.
Com o Docker instalado e funcionando, você estará preparado para explorar os demais comandos e recursos que possibilitam a criação, gerenciamento e execução de contêineres de forma eficiente.