- **1. Visão Geral do Pipeline** (Se você já a criou, pode pular)
- **2. Construção da Imagem Docker (**`**build**`**)**
- **3. Deploy para Ambiente de Teste (**`**deploy_teste**`**)**
- **4. Testes Automatizados (**`**teste**`**)**
	- 4.1. Testes de API com Postman (`test_postman`)
	- 4.2. Testes de Carga com k6 (`test_k6`)
- **5. Deploy para Produção (**`**deploy_producao**`**)**
- **6. Ferramentas Utilizadas no Pipeline** (Se você já a criou, pode pular e adicionar as novas ferramentas ou ajustar as existentes)
## 1. Visão Geral do Pipeline
(Se você já tem esta página, apenas certifique-se de que os estágios estejam atualizados com a nova lista.)
### **Nome da Página:** `1. Visão Geral do Pipeline`
### **Conteúdo Sugerido:**
Este pipeline de CI/CD automatiza o processo de desenvolvimento e implantação da aplicação Cinema API. Ele é acionado sob condições específicas e segue uma série de estágios bem definidos para garantir a qualidade, estabilidade e disponibilidade da aplicação.
### **Regras de Execução:**
O pipeline será executado nas seguintes condições:
- **Merge Request para a branch** `**main**`**:** Quando um _merge request_ for aberto tendo a branch `main` como alvo.  
	YAML_Isso garante que testes e validações iniciais ocorram antes da fusão do código._
    
	`# Exemplo: Se aplicável, adicione aqui a regra de MR # - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'`
    
- **Push para a branch** `**main**`**:** Quando houver um _push_ direto para a branch `main`.  
	YAML_Isso geralmente dispara o pipeline completo, incluindo o deploy, após a integração do código._
    
	`# Exemplo: Se aplicável, adicione aqui a regra de push # - if: '$CI_COMMIT_BRANCH == "main" && $CI_PIPELINE_SOURCE == "push"'`
    
### **Estágios do Pipeline:**
O pipeline é composto pelos seguintes estágios, executados em ordem sequencial:
YAML
`stages: - build - deploy_teste - teste - deploy_producao`
- `**build**`: Construção da imagem Docker da aplicação.
- `**deploy_teste**`: Implantação da aplicação no ambiente de teste.
- `**teste**`: Execução de testes de API e carga no ambiente de teste.
- `**deploy_producao**`: Implantação da aplicação no ambiente de produção (geralmente manual).
---
## 2. Construção da Imagem Docker (`build`)
### **Nome da Página:** `2. Construção da Imagem Docker (build)`
### **Conteúdo Sugerido:**
Este estágio é responsável por **compilar o código da aplicação e empacotá-la em uma imagem Docker**. Esta imagem é a unidade fundamental que será implantada em todos os ambientes subsequentes.
### **Objetivo:**
- Criar uma imagem Docker otimizada da aplicação `nestjs-cinema`.
- Autenticar no Docker Hub (ou registro de contêineres do GitLab) e fazer o _push_ da imagem.
- Taggear a imagem com o ID do pipeline e também como `latest`.
### **Configuração do Job:**
YAML
```html
build_image:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - echo "Fazendo build da imagem Docker..."
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin # Correção aqui
    - IMAGE_TAG=$CI_PIPELINE_ID
    - docker build -t raffaelqueiroga/nestjs-cinema:$IMAGE_TAG .
    - docker push raffaelqueiroga/nestjs-cinema:$IMAGE_TAG
    - docker tag raffaelqueiroga/nestjs-cinema:$IMAGE_TAG raffaelqueiroga/nestjs-cinema:latest
    - docker push raffaelqueiroga/nestjs-cinema:latest
```
### **Explicação:**
- `**stage: build**`: Define que este job pertence ao estágio `build`.
- `**image: docker:24**`: Utiliza uma imagem Docker que já contém o cliente Docker.
- `**services: - docker:24-dind**`: Habilita o serviço **Docker-in-Docker (dind)**. Isso permite que o GitLab _runner_ execute comandos Docker para construir imagens, pois ele terá acesso a um daemon Docker dentro do seu próprio contêiner.
- `**variables:**`: Configura variáveis de ambiente para o serviço `dind`:
	- `DOCKER_HOST: tcp://docker:2376`: Aponta para o endereço do daemon Docker do serviço `dind`.
	- `DOCKER_TLS_CERTDIR: "/certs"`: Define o diretório para certificados TLS, essencial para comunicação segura com `dind`.
- `**script:**`: Contém os comandos para construir e enviar a imagem:
	- `**echo "Fazendo build da imagem Docker..."**`: Mensagem informativa.
	- `**echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin**`: **Correção:** A forma segura de passar a senha para `docker login` é via `stdin` para evitar que a senha apareça nos logs. As variáveis `$CI_REGISTRY_USER` e `$CI_REGISTRY_PASSWORD` são variáveis de CI/CD do GitLab.
	- `**IMAGE_TAG=$CI_PIPELINE_ID**`: Define uma variável `IMAGE_TAG` com o ID único do pipeline GitLab, útil para versionamento e rastreabilidade.
	- `**docker build -t raffaelqueiroga/nestjs-cinema:$IMAGE_TAG .**`: Constrói a imagem Docker a partir do `Dockerfile` no diretório atual, taggeando-a com o nome e a TAG do pipeline.
	- `**docker push raffaelqueiroga/nestjs-cinema:$IMAGE_TAG**`: Envia a imagem taggeada para o Docker Hub.
	- `**docker tag raffaelqueiroga/nestjs-cinema:$IMAGE_TAG raffaelqueiroga/nestjs-cinema:latest**`: Cria uma TAG `latest` para a mesma imagem, indicando a versão mais recente.
	- `**docker push raffaelqueiroga/nestjs-cinema:latest**`: Envia a imagem com a TAG `latest` para o Docker Hub.
### **Artefatos Gerados:**
- Uma **imagem Docker** (`raffaelqueiroga/nestjs-cinema:$CI_PIPELINE_ID` e `raffaelqueiroga/nestjs-cinema:latest`) disponível no Docker Hub.
---
## 3. Deploy para Ambiente de Teste (`deploy_teste`)
### **Nome da Página:** `3. Deploy para Ambiente de Teste (deploy_teste)`
### **Conteúdo Sugerido:**
Este estágio é responsável por **implantar a versão mais recente da aplicação no ambiente de teste**. Ele automatiza o processo de conexão com a instância EC2 de teste, configuração do ambiente e inicialização dos contêineres Docker.
### **Objetivo:**
- Conectar-se via SSH à instância EC2 de teste.
- Garantir que as dependências necessárias estejam instaladas na EC2.
- Clonar ou atualizar o repositório da aplicação na EC2.
- Fazer login no Docker Hub na EC2.
- Puxar a imagem Docker mais recente e iniciar a aplicação usando Docker Compose.
- Verificar se a aplicação está rodando corretamente.
### **Dependências:**
- `**build_image**`: Este estágio só será executado após a imagem Docker da aplicação ter sido construída e enviada com sucesso.
### **Configuração do Job:**
YAML
`deploy_teste: stage: deploy_teste needs: - build_image # Adicionado needs para build_image image: alpine:latest before_script: - apk add --no-cache openssh-client git # Use openssh-client e ajuste o git script: - mkdir -p ~/.ssh - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa - chmod 600 ~/.ssh/id_rsa - ssh-keyscan -H "$EC2_TEST_IP" >> ~/.ssh/known_hosts || { echo "Erro ao adicionar host"; exit 1; } # Adicionado ssh-keyscan - echo "Conectando ao servidor remoto no Amazon Linux..." - | ssh -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa "$EC2_TEST_USER@$EC2_TEST_IP" << 'EOF' # Correção aqui set -e # Interrompe em caso de erro # Variáveis de ambiente para o servidor remoto DOCKER_USERNAME="$DOCKER_HUB_USERNAME" # Use variáveis com nomes claros e passe-as corretamente DOCKER_PASSWORD="$DOCKER_HUB_PASSWORD" GL_JOB_TOKEN="$CI_JOB_TOKEN" GL_SERVER_HOST="$CI_SERVER_HOST" GL_PROJECT_NAMESPACE="$CI_PROJECT_NAMESPACE" GL_PROJECT_NAME="$CI_PROJECT_NAME" APP_IMAGE="raffaelqueiroga/nestjs-cinema:latest" # Nome da imagem corrigido # Instalar dependências ausentes no Amazon Linux echo "Instalando dependências no Amazon Linux..." # Verificação e instalação segura de yum-utils para evitar erros em sistemas sem ele sudo yum install -y yum-utils || sudo apt-get update && sudo apt-get install -y yum-utils # Para compatibilidade entre distros se necessário sudo yum install -y lsof docker git || true # Removido 'sudo' para git config, que não precisa # Iniciar o serviço Docker se não estiver rodando sudo systemctl start docker || true sudo systemctl enable docker || true # Verificar se a porta 3000 está em uso e derrubar containers antigos echo "Verificando porta 3000..." if lsof -i :3000; then echo "Porta em uso. Derrubando containers antigos..." sudo docker-compose down || true fi # Verificar e criar o diretório /app, caso não exista if [ ! -d "/app" ]; then echo "Criando diretório /app..." sudo mkdir -p /app fi # Configurar o diretório /app como seguro para o Git (executado como usuário, não sudo) echo "Configurando o diretório /app como seguro para o Git..." git config --global --add safe.directory /app # Removido sudo # Clonar o repositório ou puxar as atualizações echo "Verificando se o repositório já foi clonado..." cd /app if [ ! -d ".git" ]; then echo "Clonando o repositório no servidor..." # Usar as variáveis passadas para o ambiente SSH sudo git clone https://gitlab-ci-token:$GL_JOB_TOKEN@$GL_SERVER_HOST/$GL_PROJECT_NAMESPACE/$GL_PROJECT_NAME.git . else echo "Repositório já clonado. Atualizando com git pull..." sudo git pull origin main fi # Login no Docker Hub (não interativo) echo 'Fazendo login no Docker Hub...' echo "$DOCKER_PASSWORD" | sudo docker login -u "$DOCKER_USERNAME" --password-stdin # Puxar a imagem mais recente echo "Puxando a imagem mais recente: $APP_IMAGE..." sudo docker pull "$APP_IMAGE" # Atualizar imagens e subir containers echo "Atualizando imagens e subindo containers..." sudo docker-compose up -d --remove-orphans # Verificar se a aplicação está rodando echo "Verificando aplicação..." if sudo docker ps | grep -q "3000"; then echo "Aplicação rodando com sucesso na porta 3000!" else echo "Erro: Aplicação não está rodando na porta 3000." sudo docker ps -a sudo docker logs $(sudo docker-compose ps -q app_service_name) # Substitua 'app_service_name' pelo nome do seu serviço no docker-compose exit 1 fi EOF`
### **Explicação:**
- `**stage: deploy_teste**`: Define que este job pertence ao estágio `deploy_teste`.
- `**needs: - build_image**`: Garante que o deploy só ocorra após a imagem Docker ser construída e enviada com sucesso.
- `**image: alpine:latest**`: Uma imagem base leve com Alpine Linux.
- `**before_script: - apk add --no-cache openssh-client git**`: Instala `openssh-client` (para comandos SSH/SCP) e `git` no contêiner do _runner_. **Correção:** Use `openssh-client` em vez de apenas `openssh`, que é o pacote completo do servidor.
- `**script:**`: Contém os comandos para o deploy:
	- `**mkdir -p ~/.ssh**`: Cria o diretório `.ssh` se ele não existir.
	- `**echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa**`: Salva a chave SSH privada (fornecida como variável de CI/CD `$SSH_PRIVATE_KEY`) no local padrão.
	- `**chmod 600 ~/.ssh/id_rsa**`: Define permissões restritivas para a chave SSH.
	- `**ssh-keyscan -H "$EC2_TEST_IP" >> ~/.ssh/known_hosts || { ... }**`: **Correção:** Adicionado o comando `ssh-keyscan` para adicionar o _fingerprint_ do servidor remoto aos `known_hosts`. Isso evita a mensagem de "host key verification failed" e o prompt interativo. Você precisará de uma variável `$EC2_TEST_IP` para o IP da instância de teste.
	- `**echo "Conectando ao servidor remoto no Amazon Linux..."**`: Mensagem informativa.
	- `**ssh -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa "$EC2_TEST_USER@$EC2_TEST_IP" << 'EOF'**`: Inicia a sessão SSH remota.
		- `o StrictHostKeyChecking=no`: Desabilita a verificação rigorosa da chave do host (útil em CI/CD para evitar paradas em hosts novos, mas pode ser um risco de segurança se não houver outras validações). O `ssh-keyscan` é uma alternativa mais segura se você puder prever os IPs.
		- `i ~/.ssh/id_rsa`: Especifica o arquivo de chave privada.
		- `"$EC2_TEST_USER@$EC2_TEST_IP"`: **Correção:** Use a sintaxe `user@ip` para o SSH. `$EC2_TEST_USER` deve ser uma variável de CI/CD para o usuário (ex: `ec2-user` para Amazon Linux). `$EC2_TEST_IP` seria o IP da sua instância de teste.
		- `<< 'EOF' ... EOF`: Bloco de comandos a serem executados remotamente. O `'EOF'` garante que variáveis dentro do bloco não sejam expandidas localmente.
	- **Comandos no Servidor Remoto (dentro do bloco** `**EOF**`**):**
		- `**set -e**`: Garante que qualquer erro em um comando subsequente no servidor remoto cause a interrupção do script.
		- **Variáveis de Ambiente:** Passagem de variáveis de forma explícita para dentro do ambiente SSH para maior clareza e segurança, usando nomes locais para evitar confusão com as variáveis do _runner_.
		- `**sudo yum install -y lsof docker git || true**`: **Melhoria:** Inclui uma tentativa de instalação de `yum-utils` que pode ser necessária em algumas versões do Amazon Linux para gerenciar pacotes. O `|| true` evita que o pipeline falhe se a instalação já estiver ok.
		- `**sudo systemctl start docker || true**` **e** `**sudo systemctl enable docker || true**`: **Adicionado:** Garante que o serviço Docker esteja rodando e habilitado para iniciar com o sistema.
		- `**if lsof -i :3000; then ... fi**`: Verifica se a porta `3000` (porta da sua aplicação) está em uso. Se sim, tenta derrubar os contêineres antigos com `sudo docker-compose down`. O `|| true` impede a falha se não houver contêineres rodando.
		- `**if [ ! -d "/app" ]; then ... fi**`: Verifica se o diretório `/app` existe. Se não, cria com `sudo mkdir -p /app`.
		- `**git config --global --add safe.directory /app**`: **Correção:** O comando `git config` não precisa de `sudo`, pois é uma configuração do usuário.
		- **Clonar/Atualizar Repositório:**
			- `**cd /app**`: Entra no diretório `/app`.
			- `**if [ ! -d ".git" ]; then ... else ... fi**`: Verifica se o repositório já foi clonado (`.git` existe). Se não, clona o repositório usando o token do GitLab CI/CD (`$GL_JOB_TOKEN`) para autenticação. Se já existe, apenas puxa as atualizações da branch `main`.
			- `**sudo git clone https://gitlab-ci-token:$GL_JOB_TOKEN@$GL_SERVER_HOST/$GL_PROJECT_NAMESPACE/$GL_PROJECT_NAME.git .**`: O comando de clone. Note o uso das variáveis passadas explicitamente.
		- `**echo "$DOCKER_PASSWORD" | sudo docker login -u "$DOCKER_USERNAME" --password-stdin**`: Login no Docker Hub _dentro da EC2_ usando as variáveis passadas.
		- `**sudo docker pull "$APP_IMAGE"**`: Puxa a imagem mais recente da sua aplicação. **Correção:** Usar a variável `APP_IMAGE` para o nome completo da imagem.
		- `**sudo docker-compose up -d --remove-orphans**`: Inicia os serviços definidos no `docker-compose.yml` em modo _detached_, removendo quaisquer contêineres que não estejam mais definidos.
		- **Verificação Final (**`**if sudo docker ps | grep -q "3000"; then ... else ... fi**`**):** Verifica se a porta `3000` está sendo usada por um contêiner Docker, indicando que a aplicação está rodando. Se não, imprime mensagens de erro, mostra logs e sai com falha. **Melhoria:** Adicionado `sudo docker logs` para ajudar na depuração.
---
## 4. Testes Automatizados (`teste`)
Este estágio agora conterá duas sub-páginas, uma para Postman e outra para k6.
### **Nome da Página:** `4. Testes Automatizados (teste)`
### **Conteúdo Sugerido:**
Este estágio é dedicado à execução de testes automatizados no ambiente de teste recém-implantado. Ele abrange tanto testes funcionais e de integração (Postman) quanto testes de carga e performance (k6).
---
### 4.1. Testes de API com Postman (`test_postman`)
### **Nome da Página:** `4.1. Testes de API com Postman (test_postman)`
### **Conteúdo Sugerido:**
Este job executa testes funcionais e de integração na API utilizando coleções do Postman e o Newman.
### **Objetivo:**
- Validar as funcionalidades da API no ambiente de teste, garantindo que os _endpoints_ respondam corretamente e que a lógica de negócios esteja funcionando como esperado.
### **Dependências:**
- `**deploy_teste**`: Este job só será executado após a aplicação ter sido implantada e estar rodando no ambiente de teste.
### **Configuração do Job:**
YAML
`test_postman: stage: teste needs: - deploy_teste image: postman/newman:latest script: - newman run Tests/postman/collection/nestjs-cinema.postman_collection.json --env-var "baseUrl=http://$EC2_TEST_IP:3000" # Ajuste no nome da coleção/ambiente`
### **Explicação:**
- `**stage: teste**`: Define que este job pertence ao estágio `teste`.
- `**needs: - deploy_teste**`: Garante que o Postman só rode após o deploy no ambiente de teste.
- `**image: postman/newman:latest**`: Utiliza a imagem Docker do Newman.
- `**script:**`:
	- `**newman run Tests/postman/collection/nestjs-cinema.postman_collection.json --env-var "baseUrl=http://$EC2_TEST_IP:3000"**`: **Correção:** Assume que o seu `docker-compose.yml` expõe a porta `3000` da aplicação no host da EC2. O `$EC2_TEST_IP` precisa ser passado para este job. Você pode fazer isso salvando-o como um **artefato** no `deploy_teste` e lendo-o aqui com `before_script`.YAMLYAML
        
		Para que o $EC2_TEST_IP esteja disponível:
        
		No job deploy_teste, adicione ao final do script:
        
		`# ... (final do script do deploy_teste) ... - echo "$EC2_TEST_IP" > ec2_test_ip.txt artifacts: paths: - ec2_test_ip.txt expire_in: 1 hour # Ou o tempo que for necessário`
        
		E no `test_postman`, adicione:
        
		`test_postman: # ... before_script: - EC2_TEST_IP=$(cat ec2_test_ip.txt) # Lê o IP do artefato # ...`
        
		**Ajuste os nomes dos arquivos da coleção e ambiente Postman conforme o seu projeto (ex:** `**nestjs-cinema.postman_collection.json**` **e** `**nestjs-cinema.postman_environment.json**`**).**
        
### **Critérios de Sucesso:**
- Todos os testes da coleção Postman devem passar.
---
### 4.2. Testes de Carga com k6 (`test_k6`)
### **Nome da Página:** `4.2. Testes de Carga com k6 (test_k6)`
### **Conteúdo Sugerido:**
Este job foca na **avaliação do desempenho e da capacidade da API** sob diferentes níveis de carga, utilizando a ferramenta k6.
### **Objetivo:**
- Simular o tráfego de usuários para identificar gargalos e garantir que a API possa lidar com a carga esperada no ambiente de teste.
- Executar testes de criação e listagem de filmes para medir tempos de resposta, throughput, etc.
### **Dependências:**
- `**deploy_teste**`: Necessita que o ambiente de teste esteja configurado e a aplicação rodando na EC2.
### **Configuração do Job:**
YAML
`test_k6: stage: teste needs: - deploy_teste image: grafana/k6:latest script: - k6 run Tests/k6/cinema-performance/tests/movies/PF-001\ -\ Test\ Create\ Movies.js -e API_URL=http://$EC2_TEST_IP:3000 # Ajuste o caminho do script - k6 run Tests/k6/cinema-performance/tests/movies/PF-002\ -\ Test\ List\ Movies.js -e API_URL=http://$EC2_TEST_IP:3000 # Ajuste o caminho do script`
### **Explicação:**
- `**stage: teste**`: Define que este job pertence ao estágio `teste`.
- `**needs: - deploy_teste**`: Garante que o k6 só rode após o deploy no ambiente de teste.
- `**image: grafana/k6:latest**`: Utiliza a imagem Docker do k6.
- `**script:**`:
	- `**k6 run Tests/k6/cinema-performance/tests/movies/PF-001\ -\ Test\ Create\ Movies.js -e API_URL=http://$EC2_TEST_IP:3000**`: Executa o script de teste k6 para criar filmes, passando o URL da API via variável de ambiente `API_URL`. **Correção:** Certifique-se de que o caminho para o script `.js` está correto e que o `$EC2_TEST_IP` está disponível (leia do artefato, como no Postman).
	- `**k6 run Tests/k6/cinema-performance/tests/movies/PF-002\ -\ Test\ List\ Movies.js -e API_URL=http://$EC2_TEST_IP:3000**`: Executa o script de teste k6 para listar filmes.
        
		Para que o $EC2_TEST_IP esteja disponível:
        
		Adicione a mesma lógica de before_script e artifacts do test_postman para este job.
        
### **Critérios de Sucesso:**
- Os testes de carga devem ser concluídos com sucesso. Geralmente, scripts k6 têm _thresholds_ (limites de desempenho) que, se violados, causam a falha do job.
---
## 5. Deploy para Produção (`deploy_producao`)
### **Nome da Página:** `5. Deploy para Produção (deploy_producao)`
### **Conteúdo Sugerido:**
O estágio `deploy_producao` é responsável pela **implantação final da aplicação no ambiente de produção** após todas as validações nos ambientes anteriores terem sido bem-sucedidas. Este é um estágio geralmente **manual** para garantir o controle sobre quando as mudanças vão para o ar.
### **Objetivo:**
- Conectar-se via SSH à instância EC2 de produção.
- Derrubar contêineres antigos (se existirem).
- Garantir que o diretório de aplicação esteja pronto.
- Fazer login no Docker Hub na EC2 de produção.
- Puxar a imagem Docker `latest` da aplicação e iniciar os contêineres.
### **Dependências:**
- `**test_postman**`: Necessita que os testes do Postman tenham sido concluídos.
- `**test_k6**`: Necessita que os testes de carga com k6 tenham sido concluídos.
### **Configuração do Job:**
YAML
`deploy_producao: stage: deploy_producao needs: - test_postman - test_k6 image: alpine:latest before_script: - apk add --no-cache openssh-client git # Use openssh-client e git script: - mkdir -p ~/.ssh - echo "$SSH_PRIVATE_KEY_PROD" > ~/.ssh/id_rsa # Variável para chave de produção - chmod 600 ~/.ssh/id_rsa - ssh-keyscan -H "$EC2_PROD_IP" >> ~/.ssh/known_hosts || { echo "Erro ao adicionar host"; exit 1; } # Adicionado ssh-keyscan - | ssh -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa "$EC2_PROD_USER@$EC2_PROD_IP" << 'EOF' # Correção aqui set -e # Variáveis de ambiente para o servidor remoto DOCKER_USERNAME="$DOCKER_HUB_USERNAME" DOCKER_PASSWORD="$DOCKER_HUB_PASSWORD" APP_IMAGE="raffaelqueiroga/nestjs-cinema:latest" # Nome da imagem echo "Conectando ao servidor de produção..." # Garante que o diretório /app existe e configura if [ ! -d "/app" ]; then echo "Criando diretório /app..." sudo mkdir -p /app fi # Para e remove containers antigos no diret diretório /app echo "Parando e removendo containers antigos..." cd /app || { echo "Erro: Diretório /app não existe ou não é acessível."; exit 1; } sudo docker-compose down || true # Login no Docker Hub (não interativo) echo "Fazendo login no Docker Hub..." echo "$DOCKER_PASSWORD" | sudo docker login -u "$DOCKER_USERNAME" --password-stdin # Baixando e atualizando a imagem mais recente echo "Baixando nova imagem para produção: $APP_IMAGE..." sudo docker pull "$APP_IMAGE" # Subir containers com Docker Compose echo "Subindo containers com Docker Compose..." sudo docker-compose up -d --remove-orphans # Verificar se a aplicação está rodando echo "Verificando aplicação em produção..." if sudo docker ps | grep -q "3000"; then echo "Aplicação rodando com sucesso na porta 3000 em produção!" else echo "Erro: Aplicação não está rodando na porta 3000 em produção." sudo docker ps -a sudo docker logs $(sudo docker-compose ps -q app_service_name) # Substitua 'app_service_name' exit 1 fi EOF when: manual # Garante que o deploy é manual`
### **Explicação:**
- `**stage: deploy_producao**`: Define que este job pertence ao estágio `deploy_producao`.
- `**needs: - test_postman - test_k6**`: Garante que o deploy para produção só ocorra após os testes no ambiente de teste terem passado com sucesso.
- `**image: alpine:latest**`: Imagem base leve.
- `**before_script: - apk add --no-cache openssh-client git**`: Instala as ferramentas SSH e Git no _runner_.
- `**script:**`: Contém os comandos para o deploy em produção:
	- `**echo "$SSH_PRIVATE_KEY_PROD" > ~/.ssh/id_rsa**`: **Correção:** É uma boa prática usar uma chave SSH **separada** para produção (`$SSH_PRIVATE_KEY_PROD`) para maior segurança.
	- `**ssh-keyscan -H "$EC2_PROD_IP" >> ~/.ssh/known_hosts || { ... }**`: **Adicionado:** Para a EC2 de produção, similar ao ambiente de teste. Você precisará de uma variável `$EC2_PROD_IP`.
	- `**ssh -o StrictHostKeyChecking=no -i ~/.ssh/id_rsa "$EC2_PROD_USER@$EC2_PROD_IP" << 'EOF'**`: Conecta via SSH à EC2 de produção. Use variáveis `$EC2_PROD_USER` e `$EC2_PROD_IP`.
	- **Comandos no Servidor Remoto (dentro do bloco** `**EOF**`**):**
		- **Variáveis de Ambiente**: Similar ao `deploy_teste`, passando variáveis para o ambiente remoto.
		- **Verificação/Criação de** `**/app**`: Garante que o diretório da aplicação exista.
		- `**cd /app || { ... }**`: Navega para o diretório `/app`. A adição `|| { ... }` é uma **correção** para garantir que o script saia se o diretório não puder ser acessado, evitando erros subsequentes.
		- `**sudo docker-compose down || true**`: Para e remove os contêineres da versão antiga.
		- **Login Docker Hub**: Login para puxar a imagem.
		- `**sudo docker pull "$APP_IMAGE"**`: Puxa a imagem `latest` para a produção.
		- `**sudo docker-compose up -d --remove-orphans**`: Sobe a nova versão da aplicação.
		- **Verificação Final**: Garante que a aplicação esteja rodando na porta `3000`. Incluindo logs para depuração.
- `**when: manual**`: **Correção e Recomendação:** Mantido `manual` para o deploy de produção. Isso significa que o pipeline fará todos os passos até `test_k6`, mas o `deploy_producao` só será iniciado manualmente no GitLab UI. Isso é crucial para ambientes de produção.
### **Critérios de Sucesso:**
- O comando SSH deve ser executado com sucesso e a aplicação deve estar rodando e acessível na porta `3000` na instância de produção.
---
## 6. Ferramentas Utilizadas no Pipeline
(Se você já tem esta página, adicione as ferramentas ou ajuste as existentes.)
### **Nome da Página:** `6. Ferramentas Utilizadas no Pipeline`
### **Conteúdo Sugerido:**
Este pipeline de CI/CD utiliza uma variedade de ferramentas e tecnologias para automatizar o processo de desenvolvimento, teste e implantação da Cinema API. Abaixo estão as principais ferramentas e seus papéis:
- **GitLab CI/CD**: A plataforma central para orquestrar e executar todo o pipeline. Define os estágios, jobs, dependências e as regras de execução.
- **Docker**: Tecnologia de contêineres utilizada para empacotar a aplicação em uma imagem leve e portátil. O Docker permite isolar a aplicação e suas dependências, garantindo que ela funcione de forma consistente em diferentes ambientes.
	- **Imagens Docker**: `docker:24`, `docker:24-dind` (Docker-in-Docker para construir imagens dentro do pipeline).
- **Docker Hub**: Repositório de imagens Docker onde a imagem da Cinema API é armazenada e de onde é puxada para os ambientes de teste e produção.
- **Alpine Linux**: Uma distribuição Linux leve e minimalista, usada como imagem base (`alpine:latest`) para os jobs de deploy, pois contém apenas o essencial e é muito eficiente em termos de tamanho e recursos.
- **OpenSSH Client**: Ferramenta para estabelecimento de conexões seguras via SSH e transferência de arquivos (SCP) para as instâncias EC2.
- **Git**: Sistema de controle de versão distribuído. Utilizado nos servidores remotos para clonar ou atualizar o código do repositório GitLab.
- **Docker Compose**: Ferramenta para definir e executar aplicações Docker multi-contêineres. Utilizado para orquestrar a subida da aplicação e seus serviços dependentes nas instâncias EC2 de teste e produção.
- **Postman / Newman**: Postman é uma plataforma popular para desenvolvimento e teste de APIs. Newman é o executor de linha de comando do Postman, permitindo a automação dos testes funcionais e de integração da API dentro do pipeline.
	- **Imagens Docker**: `postman/newman:latest`
- **k6**: Ferramenta de código aberto para testes de carga e performance, escrita em Go e controlada via JavaScript. Utilizada para simular tráfego de usuários e avaliar a resiliência e o desempenho da API.
	- **Imagens Docker**: `grafana/k6:latest`
- **AWS (Amazon Web Services)**: Provedor de nuvem que hospeda as instâncias EC2 (Elastic Compute Cloud) para os ambientes de teste e produção.
---
**Observações Importantes:**
- **Variáveis de CI/CD**: Certifique-se de que todas as variáveis usadas (ex: `SSH_PRIVATE_KEY`, `SSH_PRIVATE_KEY_PROD`, `EC2_TEST_USER`, `EC2_TEST_IP`, `EC2_PROD_USER`, `EC2_PROD_IP`, `DOCKER_HUB_USERNAME`, `DOCKER_HUB_PASSWORD`, etc.) estejam configuradas no seu projeto GitLab em **Settings > CI/CD > Variables**. Use a opção "Mask variable" para valores sensíveis como chaves e senhas.
- `**docker-compose.yml**`: Este pipeline assume que você tem um arquivo `docker-compose.yml` na raiz do seu projeto que define como sua aplicação deve ser executada.
- **Nome do Serviço Docker Compose**: No `deploy_teste` e `deploy_producao`, onde há `sudo docker logs $(sudo docker-compose ps -q app_service_name)`, você precisará substituir `app_service_name` pelo nome do serviço da sua aplicação definido no seu `docker-compose.yml`.