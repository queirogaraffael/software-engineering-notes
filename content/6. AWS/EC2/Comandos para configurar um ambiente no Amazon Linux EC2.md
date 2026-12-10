A seguir, apresentamos um conjunto de comandos para configurar um ambiente de desenvolvimento no **Amazon Linux EC2**, incluindo a instalação do **Node.js** e **npm**.
## 1. Atualizar o sistema
Antes de instalar qualquer pacote, é recomendado atualizar os pacotes do sistema:
```
sudo yum update -y
```
_Este comando atualiza todos os pacotes disponíveis no repositório do Amazon Linux para garantir que você tenha as versões mais recentes._
## 2. Instalar compiladores e ferramentas essenciais
Algumas dependências, como **gcc-c++** e **make**, são necessárias para compilar certos pacotes:
```
sudo yum install gcc-c++ make -y
```
_Este comando instala compiladores essenciais para a compilação de pacotes do Node.js e outras dependências._
## 3. Verificar se o `curl` está instalado
O `curl` é necessário para baixar arquivos de fontes externas. Para verificar se já está instalado:
```
curl --version
```
Se o comando acima não retornar uma versão do `curl`, instale-o com:
```
sudo yum install curl -y
```
_O `curl` é usado para transferir dados via diversos protocolos, como HTTP e HTTPS._
## 4. Criar um diretório para o projeto
```
mkdir serverestApi
cd serverestApi
```
📌 _Criamos e acessamos um diretório chamado `serverestApi`, onde nosso projeto será configurado._
## 5. Instalar o Node.js e npm
Para instalar a versão mais recente do **Node.js**, utilize o seguinte comando:
```
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo -E bash - sudo yum install -y nodejs
```
O primeiro comando baixa e executa o script do NodeSource para configurar o repositório do Node.js. O segundo comando instala o Node.js e seu gerenciador de pacotes, npm.
Se ocorrer algum erro relacionado ao apt-get, tente instalar apenas o Node.js diretamente:
```
sudo yum install -y nodejs
```
## 6. Verificar a instalação do Node.js e npm
Após a instalação, verifique se o **Node.js** e o **npm** foram instalados corretamente:
```
node --version
npm --version
```
_Esses comandos retornam as versões do Node.js e do npm instaladas no sistema._