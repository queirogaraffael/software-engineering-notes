- **1. Visão Geral do Pipeline**
- **2. Testes Unitários e de Integração (**`**test_api_unit_integration**`**)**
- **3. Construção da Imagem Docker (**`**build**`**)**
- **4. Provisionamento da Infraestrutura (**`**provision_infrastructure**`**)**
- **5. Configuração do Ambiente de Testes (**`**setup_test_env**`**)**
- **6. Testes de API com Postman (**`**test_postman**`**)**
- **7. Testes de Carga com k6 (**`**test_k6**`**)**
- **8. Limpeza do Ambiente de Testes (**`**cleanup_env**`**)**
- **9. Implantação (**`**deploy**`**)**
- **10. Ferramentas Utilizadas no Pipeline**
## 1. Visão Geral do Pipeline
Esta será sua página introdutória, explicando o propósito e a estrutura geral.
### **Nome da Página:** `1. Visão Geral do Pipeline`
### **Conteúdo Sugerido:**
Este pipeline de CI/CD automatiza o processo de desenvolvimento e implantação da aplicação Cinema API. Ele é acionado sob condições específicas e segue uma série de estágios bem definidos para garantir a qualidade, estabilidade e disponibilidade da aplicação.
### **Regras de Execução:**
O pipeline será executado nas seguintes condições:
- **Merge Request para a branch** `**main**`**:** Quando um _merge request_ for aberto tendo a branch `main` como alvo.  
	YAML_Isso garante que testes e validações iniciais ocorram antes da fusão do código._
	- `if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main"'`
- **Push para a branch** `**main**`**:** Quando houver um _push_ direto para a branch `main`.  
	YAML_Isso geralmente dispara o pipeline completo, incluindo o deploy, após a integração do código._
	- `if: '$CI_COMMIT_BRANCH == "main" && $CI_PIPELINE_SOURCE == "push"'`
### **Estágios do Pipeline:**
O pipeline é composto pelos seguintes estágios, executados em ordem sequencial:
YAML
`stages: - test_api_unit_integration - build - provision_infrastructure - setup_test_env - test_postman - test_k6 - cleanup - deploy`
- `**test_api_unit_integration**`: Testes unitários e de integração da API.
- `**build**`: Construção da imagem Docker da aplicação.
- `**provision_infrastructure**`: Provisionamento da infraestrutura com Terraform.
- `**setup_test_env**`: Configuração do ambiente de testes na infraestrutura provisionada.
- `**test_postman**`: Execução de testes de API com Postman/Newman.
- `**test_k6**`: Execução de testes de carga e performance com k6.
- `**cleanup**`: Limpeza do ambiente de testes.
- `**deploy**`: Implantação da aplicação em produção (manual).
---
## 2. Testes Unitários e de Integração (`test_api_unit_integration`)
### **Nome da Página:** `2. Testes Unitários e de Integração (test_api_unit_integration)`
### **Conteúdo Sugerido:**
Este estágio é responsável por **validar o código-fonte da Cinema API através de testes unitários e de integração**. Ele garante que novas alterações não introduzam regressões e que as funcionalidades existentes continuem a operar como esperado.
### **Objetivo:**
- Executar todos os testes de unidade e integração definidos no projeto `cinema-api`.
- Verificar a correção e a robustez do código antes de prosseguir para as próximas etapas.
### **Configuração do Job:**
YAML
`unit_and_integration_tests: stage: test_api_unit_integration image: maven:3.8.6-openjdk-17 script: - cd cinema-api - mvn verify`
### **Explicação:**
- `**stage: test_api_unit_integration**`: Define que este job pertence ao estágio `test_api_unit_integration`.
- `**image: maven:3.8.6-openjdk-17**`: Utiliza uma imagem Docker que já contém o **Maven** e o **OpenJDK 17**, ambiente necessário para compilar e executar a aplicação Java.
- `**script:**`: Contém os comandos que serão executados sequencialmente:
	- `**cd cinema-api**`: Navega até o diretório `cinema-api`, onde o projeto Maven da aplicação está localizado.
	- `**mvn verify**`: Executa o ciclo de vida `verify` do Maven. Este comando compila o código, executa os testes unitários e de integração configurados no projeto e verifica se todos passaram.
### **Critérios de Sucesso:**
- Todos os testes unitários e de integração devem passar com sucesso. Qualquer falha neste estágio impedirá a execução dos estágios subsequentes, garantindo que apenas código funcional avance no pipeline.
---
## 3. Construção da Imagem Docker (`build`)
### **Nome da Página:** `3. Construção da Imagem Docker (build)`
### **Conteúdo Sugerido:**
O estágio `build` é responsável por **empacotar a aplicação Cinema API em uma imagem Docker**. Esta imagem será a unidade que será implantada nos ambientes subsequentes.
### **Objetivo:**
- Criar uma imagem Docker otimizada da aplicação Cinema API.
- Autenticar no Docker Hub e fazer o _push_ da imagem para o repositório.
- Taggear a imagem com o ID do pipeline e como `latest` para facilitar o uso.
### **Configuração do Job:**
YAML
`build_image: stage: build needs: - unit_and_integration_tests image: docker:24 services: - docker:24-dind variables: DOCKER_HOST: tcp://docker:2376 DOCKER_TLS_CERTDIR: "/certs" script: - echo "Fazendo build da imagem Docker..." - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin - IMAGE_TAG=$CI_PIPELINE_ID - docker build -t raffaelqueiroga/cinema-api:$IMAGE_TAG . - docker push raffaelqueiroga/cinema-api:$IMAGE_TAG - docker tag raffaelqueiroga/cinema-api:$IMAGE_TAG raffaelqueiroga/cinema-api:latest - docker push raffaelqueiroga/cinema-api:latest - echo "Imagem Docker construída e enviada para o Docker Hub."`
### **Explicação:**
- `**stage: build**`: Define que este job pertence ao estágio `build`.
- `**needs: - unit_and_integration_tests**`: Indica que este job só será executado **após** a conclusão bem-sucedida do job `unit_and_integration_tests`.
- `**image: docker:24**`: Utiliza uma imagem Docker que contém o cliente Docker.
- `**services: - docker:24-dind**`: Habilita o serviço **Docker-in-Docker (dind)**. Isso permite que o GitLab _runner_ execute comandos Docker para construir imagens, pois ele terá acesso a um daemon Docker dentro do seu próprio contêiner.
- `**variables:**`: Configura variáveis de ambiente para o serviço `dind`:
	- `DOCKER_HOST: tcp://docker:2376`: Aponta para o endereço do daemon Docker do serviço `dind`.
	- `DOCKER_TLS_CERTDIR: "/certs"`: Define o diretório para certificados TLS, essencial para comunicação segura com `dind`.
- `**script:**`: Contém os comandos para construir e enviar a imagem:
	- `**echo "Fazendo build da imagem Docker..."**`: Mensagem informativa.
	- `**echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin**`: Autentica no Docker Hub usando variáveis de CI/CD do GitLab (`$CI_REGISTRY_USER` e `$CI_REGISTRY_PASSWORD`).
	- `**IMAGE_TAG=$CI_PIPELINE_ID**`: Define uma variável `IMAGE_TAG` com o ID único do pipeline GitLab, útil para versionamento.
	- `**docker build -t raffaelqueiroga/cinema-api:$IMAGE_TAG .**`: Constrói a imagem Docker a partir do `Dockerfile` no diretório atual, taggeando-a com o nome e a TAG do pipeline.
	- `**docker push raffaelqueiroga/cinema-api:$IMAGE_TAG**`: Envia a imagem taggeada para o Docker Hub.
	- `**docker tag raffaelqueiroga/cinema-api:$IMAGE_TAG raffaelqueiroga/cinema-api:latest**`: Cria uma TAG `latest` para a mesma imagem, indicando a versão mais recente.
	- `**docker push raffaelqueiroga/cinema-api:latest**`: Envia a imagem com a TAG `latest` para o Docker Hub.
	- `**echo "Imagem Docker construída e enviada para o Docker Hub."**`: Mensagem de conclusão.
### **Artefatos Gerados:**
- Uma **imagem Docker** (`raffaelqueiroga/cinema-api:$CI_PIPELINE_ID` e `raffaelqueiroga/cinema-api:latest`) disponível no Docker Hub.
---
## 4. Provisionamento da Infraestrutura (`provision_infrastructure`)
### **Nome da Página:** `4. Provisionamento da Infraestrutura (provision_infrastructure)`
### **Conteúdo Sugerido:**
Este estágio é responsável por **provisionar e gerenciar a infraestrutura necessária para o ambiente de testes** usando Infrastructure as Code (IaC) com Terraform.
### **Objetivo:**
- Garantir que a infraestrutura subjacente (ex: instâncias EC2, redes, etc.) esteja disponível e configurada corretamente antes que a aplicação seja implantada no ambiente de testes.
### **Configuração do Job:**
YAML
`provision_infrastructure: stage: provision_infrastructure image: hashicorp/terraform:1.6.6 script: - echo "Provisionando infraestrutura com Terraform..." - echo "Acessando o diretório do Terraform..." - cd infra/terraform - echo "Configurando o backend do Terraform..." - terraform init - echo "Aplicando o Terraform..." - terraform apply -auto-approve - echo "Infraestrutura provisionada com sucesso!" variables: AWS_ACCESS_KEY_ID: $AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY: $AWS_SECRET_ACCESS_KEY AWS_DEFAULT_REGION: $AWS_DEFAULT_REGION`
### **Explicação:**
- `**stage: provision_infrastructure**`: Define que este job pertence ao estágio `provision_infrastructure`.
- `**image: hashicorp/terraform:1.6.6**`: Utiliza uma imagem Docker oficial que contém o **Terraform** na versão especificada.
- `**script:**`: Contém os comandos para executar o Terraform:
	- `**echo "Provisionando infraestrutura com Terraform..."**`: Mensagem informativa.
	- `**echo "Acessando o diretório do Terraform..."**`: Mensagem informativa.
	- `**cd infra/terraform**`: Navega até o diretório `infra/terraform`, onde os arquivos de configuração do Terraform (`.tf`) estão localizados.
	- `**echo "Configurando o backend do Terraform..."**`: Mensagem informativa.
	- `**terraform init**`: Inicializa o Terraform. Este comando baixa os provedores necessários e configura o _backend_ (onde o estado do Terraform é armazenado, geralmente em um bucket S3).
	- `**echo "Aplicando o Terraform..."**`: Mensagem informativa.
	- `**terraform apply -auto-approve**`: Aplica as configurações definidas nos arquivos `.tf`. Ele cria, atualiza ou destrói recursos na AWS conforme o plano. O flag `auto-approve` evita a necessidade de confirmação manual, essencial em pipelines automatizados.
	- `**echo "Infraestrutura provisionada com sucesso!"**`: Mensagem de conclusão.
- `**variables:**`: Define variáveis de ambiente que o Terraform utilizará para autenticar na AWS. Estas devem ser configuradas como **variáveis de CI/CD protegidas e mascaradas** no GitLab:
	- `AWS_ACCESS_KEY_ID`: Sua chave de acesso AWS.
	- `AWS_SECRET_ACCESS_KEY`: Sua chave secreta AWS.
	- `AWS_DEFAULT_REGION`: A região padrão da AWS onde os recursos serão provisionados.
### **Critérios de Sucesso:**
- O comando `terraform apply` deve ser executado com sucesso, indicando que a infraestrutura foi provisionada conforme o esperado.
---
## 5. Configuração do Ambiente de Testes (`setup_test_env`)
### **Nome da Página:** `5. Configuração do Ambiente de Testes (setup_test_env)`
### **Conteúdo Sugerido:**
Este estágio é crucial para **configurar o ambiente de testes na instância EC2 provisionada**, garantindo que a aplicação esteja pronta para receber os testes.
### **Objetivo:**
- Estabelecer uma conexão SSH segura com a instância EC2 de teste.
- Copiar os arquivos necessários (como `docker-compose.yml`) para a EC2.
- Fazer o _pull_ da imagem Docker da aplicação e iniciar os contêineres usando Docker Compose.
- Monitorar a saúde dos contêineres até que estejam prontos e acessíveis.
- Capturar o IP público da instância EC2 e salvá-lo como um artefato para uso em estágios subsequentes.
### **Configuração do Job:**
YAML
`setup_test_env: stage: setup_test_env needs: - build_image - provision_infrastructure # Adicionado needs para garantir que a infraestrutura esteja pronta script: - set -e - echo "$PRIVATE_KEY" > my_key_pair.pem - chmod 600 my_key_pair.pem - mkdir -p ~/.ssh - echo "Adicionando host ao known_hosts..." - ssh-keyscan -H ec2-user@"$TEST_EC2_SSH_TARGET" >> ~/.ssh/known_hosts || { echo "Erro ao adicionar host"; exit 1; } - echo "Criando diretório remoto e copiando arquivos..." - ssh -i my_key_pair.pem ec2-user@"$TEST_EC2_SSH_TARGET" "mkdir -p /home/ec2-user/cinema-api" || { echo "Erro ao criar diretório remoto"; exit 1; } - scp -i my_key_pair.pem docker-compose.yml ec2-user@"$TEST_EC2_SSH_TARGET":/home/ec2-user/cinema-api || { echo "Erro ao copiar docker-compose.yml"; exit 1; } - echo "Executando comandos remotos..." - | ssh -i my_key_pair.pem ec2-user@"$TEST_EC2_SSH_TARGET" << 'EOF' set -e # <- Garante que falhas aqui dentro abortem echo "Limpando Docker..." docker system prune -a --volumes -f echo "Logando no Docker Hub..." echo "$DOCKER_HUB_PASSWORD" | docker login -u "$DOCKER_HUB_USERNAME" --password-stdin echo "Puxando imagem Docker..." docker pull raffaelqueiroga/cinema-api:latest # Corrigido para a imagem real echo "Subindo containers com Docker Compose..." cd /home/ec2-user/cinema-api docker-compose up -d echo "Aguardando containers ficarem saudáveis..." timeout=60 while [ \$timeout -gt 0 ]; do unhealthy=\$(docker ps --filter "health=unhealthy" --format '{{.Names}}') starting=\$(docker ps --filter "health=starting" --format '{{.Names}}') if [ -z "\$unhealthy" ] && [ -z "\$starting" ]; then echo "Todos os containers estão saudáveis!" break fi echo "Aguardando containers... restante: \$timeout segundos" sleep 5 timeout=\$((timeout - 5)) done if [ ! -z "\$(docker ps --filter "health=unhealthy" --format '{{.Names}}')" ]; then echo "Alguns containers estão com problemas de saúde!" docker ps --filter "health=unhealthy" exit 1 fi EOF - echo "Salvando IP" - mkdir -p artifacts - echo "$TEST_EC2_SSH_TARGET" > artifacts/ec2_ip.txt artifacts: paths: - artifacts/ec2_ip.txt`
### **Explicação:**
- `**stage: setup_test_env**`: Define que este job pertence ao estágio `setup_test_env`.
- `**needs: - build_image - provision_infrastructure**`: Garante que a imagem Docker já foi construída e a infraestrutura já foi provisionada antes de tentar configurar o ambiente.
- `**script:**`: Contém os comandos para configurar o ambiente de teste:
	- `**set -e**`: Garante que o script sairá imediatamente se qualquer comando falhar.
	- **Configuração da Chave SSH:**
		- `**echo "$PRIVATE_KEY" > my_key_pair.pem**`: Salva a chave privada SSH (fornecida como variável de CI/CD `$PRIVATE_KEY`) em um arquivo temporário.
		- `**chmod 600 my_key_pair.pem**`: Define as permissões corretas para a chave privada (somente leitura para o proprietário).
		- `**mkdir -p ~/.ssh**`: Garante que o diretório `.ssh` exista.
		- `**ssh-keyscan -H ec2-user@"$TEST_EC2_SSH_TARGET" >> ~/.ssh/known_hosts || { ... }**`: Adiciona o _fingerprint_ do host EC2 ao arquivo `known_hosts` para evitar prompts de segurança e garantir uma conexão SSH sem problemas. `TEST_EC2_SSH_TARGET` deve ser o IP ou DNS da sua EC2.
	- **Cópia de Arquivos e Criação de Diretório Remoto:**
		- `**ssh -i my_key_pair.pem ec2-user@"$TEST_EC2_SSH_TARGET" "mkdir -p /home/ec2-user/cinema-api" || { ... }**`: Conecta via SSH à EC2 e cria o diretório remoto `~/cinema-api` para a aplicação.
		- `**scp -i my_key_pair.pem docker-compose.yml ec2-user@"$TEST_EC2_SSH_TARGET":/home/ec2-user/cinema-api || { ... }**`: Copia o arquivo `docker-compose.yml` para o diretório recém-criado na EC2.
	- **Execução de Comandos Remotos (**`**ssh << 'EOF' ... EOF**`**):** Todos os comandos dentro do bloco `EOF` são executados na instância EC2:
		- `**set -e**`: Garante que qualquer falha dentro deste bloco remoto aborte a execução.
		- `**docker system prune -a --volumes -f**`: Limpa o ambiente Docker na EC2, removendo contêineres, imagens e volumes não utilizados para garantir um ambiente limpo para o teste.
		- `**echo "$DOCKER_HUB_PASSWORD" | docker login -u "$DOCKER_HUB_USERNAME" --password-stdin**`: Realiza o login no Docker Hub _dentro da EC2_ para que ela possa puxar a imagem da sua aplicação.
		- `**docker pull raffaelqueiroga/cinema-api:latest**`: Baixa a imagem mais recente da Cinema API do Docker Hub para a EC2.
		- `**cd /home/ec2-user/cinema-api**`: Navega para o diretório da aplicação na EC2.
		- `**docker-compose up -d**`: Inicia os serviços definidos no `docker-compose.yml` em modo _detached_ (segundo plano).
		- **Loop de Verificação de Saúde (**`**timeout=60 ... if [ ! -z ... ]**`**):** Um loop aguarda até que todos os contêineres da aplicação estejam saudáveis (ou atinge um _timeout_ de 60 segundos). Isso é crucial para garantir que a aplicação esteja pronta antes que os testes sejam executados. Se houver contêineres não saudáveis, o job falha.
	- **Salvamento do IP como Artefato:**
		- `**mkdir -p artifacts**`: Cria um diretório `artifacts` para armazenar o IP.
		- `**echo "$TEST_EC2_SSH_TARGET" > artifacts/ec2_ip.txt**`: Salva o IP da EC2 em um arquivo `ec2_ip.txt`.
- `**artifacts: paths: - artifacts/ec2_ip.txt**`: Define que o arquivo `ec2_ip.txt` deve ser salvo como um artefato do job, tornando-o disponível para jobs subsequentes que precisem do IP da EC2.
### **Artefatos Gerados:**
- Arquivo `ec2_ip.txt` contendo o IP público da instância EC2 de teste.
---
## 6. Testes de API com Postman (`test_postman`)
### **Nome da Página:** `6. Testes de API com Postman (test_postman)`
### **Conteúdo Sugerido:**
Este estágio é dedicado à **execução de testes funcionais e de integração da API** usando as coleções e ambientes do Postman, automatizados via Newman.
### **Objetivo:**
- Validar as funcionalidades da API, garantindo que os _endpoints_ respondam corretamente e que a lógica de negócios esteja funcionando como esperado.
### **Dependências:**
- `**setup_test_env**`: Necessita que o ambiente de teste esteja configurado e a aplicação rodando na EC2.
### **Tecnologias Utilizadas:**
- `**Postman Newman**`: Executor de linha de comando do Postman, permitindo a automação das coleções de testes.
### **Configuração do Job:**
YAML
`test_postman: stage: test_postman needs: - setup_test_env before_script: - PUBLIC_IP=$(cat artifacts/ec2_ip.txt) image: postman/newman script: - newman run Tests/postman/collection/nestjs-cinema.postman_collection.json \ --environment Tests/postman/environment/environment-nestjs-cinema.postman_environment.json \ --env-var "base_url=http://$PUBLIC_IP:3000"`
### **Explicação:**
- `**stage: test_postman**`: Define que este job pertence ao estágio `test_postman`.
- `**needs: - setup_test_env**`: Garante que este job só será executado após a conclusão bem-sucedida do `setup_test_env`, o que significa que a aplicação já estará rodando na EC2.
- `**before_script:**`: Comandos executados antes do `script` principal do job:
	- `**PUBLIC_IP=$(cat artifacts/ec2_ip.txt)**`: Lê o IP público da EC2 que foi salvo como artefato no estágio anterior e o armazena na variável `PUBLIC_IP`.
- `**image: postman/newman**`: Utiliza uma imagem Docker que contém o **Newman**, a ferramenta de linha de comando do Postman.
- `**script:**`: Executa os testes do Postman:
	- `**newman run Tests/postman/collection/nestjs-cinema.postman_collection.json \**`: Executa a coleção de testes do Postman especificada.
	- `**-environment Tests/postman/environment/environment-nestjs-cinema.postman_environment.json \**`: Carrega o arquivo de ambiente do Postman, que pode conter variáveis para os testes.
	- `**-env-var "base_url=http://$PUBLIC_IP:3000"**`: Sobrescreve (ou define) a variável de ambiente `base_url` dentro do Newman, usando o IP público da EC2 obtido. Isso garante que os testes apontem para a instância correta da API. A porta `3000` é a porta padrão para a API na sua configuração.
### **Critérios de Sucesso:**
- Todos os testes da coleção Postman devem passar. Qualquer falha indica um problema na API e impede o avanço do pipeline.
---
## 7. Testes de Carga com k6 (`test_k6`)
### **Nome da Página:** `7. Testes de Carga com k6 (test_k6)`
### **Conteúdo Sugerido:**
Este estágio foca na **avaliação do desempenho e da capacidade da API** sob diferentes níveis de carga, utilizando a ferramenta k6.
### **Objetivo:**
- Simular o tráfego de usuários para identificar gargalos e garantir que a API possa lidar com a carga esperada.
- Executar testes de criação e listagem de filmes para medir tempos de resposta, throughput, etc.
### **Dependências:**
- `**setup_test_env**`: Necessita que o ambiente de teste esteja configurado e a aplicação rodando na EC2.
### **Tecnologias Utilizadas:**
- `**k6**`: Ferramenta de teste de carga moderna e _developer-centric_.
### **Configuração do Job:**
YAML
`test_k6: stage: test_k6 needs: - setup_test_env before_script: - PUBLIC_IP=$(cat artifacts/ec2_ip.txt) image: grafana/k6 script: - k6 run -e API_URL=http://$PUBLIC_IP:3000 "Tests/k6/cinema-performance/tests/movies/PF-001 - Test Create Movies.js" # Aspas adicionadas - k6 run -e API_URL=http://$PUBLIC_IP:3000 "Tests/k6/cinema-performance/tests/movies/PF-002 - Test List Movies.js" # Aspas adicionadas`
### **Explicação:**
- `**stage: test_k6**`: Define que este job pertence ao estágio `test_k6`.
- `**needs: - setup_test_env**`: Garante que este job só será executado após a conclusão bem-sucedida do `setup_test_env`.
- `**before_script:**`: Comandos executados antes do `script` principal do job:
	- `**PUBLIC_IP=$(cat artifacts/ec2_ip.txt)**`: Lê o IP público da EC2 que foi salvo como artefato no estágio `setup_test_env` e o armazena na variável `PUBLIC_IP`.
- `**image: grafana/k6**`: Utiliza uma imagem Docker que contém o **k6**.
- `**script:**`: Executa os testes de carga:
	- `**k6 run -e API_URL=http://$PUBLIC_IP:3000 "Tests/k6/cinema-performance/tests/movies/PF-001 - Test Create Movies.js"**`: Executa o script de teste k6 para criar filmes, passando o URL da API via variável de ambiente `API_URL`. As aspas são essenciais devido aos espaços no nome do arquivo.
	- `**k6 run -e API_URL=http://$PUBLIC_IP:3000 "Tests/k6/cinema-performance/tests/movies/PF-002 - Test List Movies.js"**`: Executa o script de teste k6 para listar filmes, também passando o URL da API.
### **Critérios de Sucesso:**
- Os testes de carga devem ser concluídos com sucesso. É comum que os scripts k6 tenham _thresholds_ (limites) definidos, e se esses limites forem violados (ex: tempo de resposta muito alto, taxa de erro elevada), o job pode falhar, indicando um problema de performance.
---
## 8. Limpeza do Ambiente de Testes (`cleanup_env`)
### **Nome da Página:** `8. Limpeza do Ambiente de Testes (cleanup_env)`
### **Conteúdo Sugerido:**
Este estágio é responsável por **limpar os recursos Docker na instância EC2 de teste** após a conclusão dos testes, garantindo que o ambiente esteja pronto para um próximo ciclo ou para evitar o consumo desnecessário de recursos.
### **Objetivo:**
- Parar e remover todos os contêineres, imagens e volumes Docker do ambiente de teste na EC2.
- Liberar recursos e garantir que o ambiente esteja em um estado limpo.
### **Dependências:**
- `**test_postman**`: Necessita que os testes do Postman tenham sido concluídos.
- `**test_k6**`: Necessita que os testes de carga com k6 tenham sido concluídos.
### **Configuração do Job:**
YAML
`cleanup_env: stage: cleanup # Garantir que está no estágio 'cleanup' needs: - test_postman - test_k6 script: - set -e - echo "$PRIVATE_KEY" > my_key_pair.pem - chmod 600 my_key_pair.pem - mkdir -p ~/.ssh - echo "Adicionando host ao known_hosts..." - ssh-keyscan -H ec2-user@"$TEST_EC2_SSH_TARGET" >> ~/.ssh/known_hosts || { echo "Erro ao adicionar host"; exit 1; } - echo "Conectando à EC2 e limpando Docker..." - | ssh -i my_key_pair.pem ec2-user@"$TEST_EC2_SSH_TARGET" << 'EOF' set -e echo "Parando todos os containers..." docker stop \$(docker ps -aq) || true echo "Removendo todos os containers..." docker rm \$(docker ps -aq) || true echo "Removendo todas as imagens..." docker rmi \$(docker images -aq) || true echo "Removendo todos os volumes..." docker volume prune -f || true echo "Removendo todas as redes não utilizadas..." docker network prune -f || true echo "Ambiente Docker limpo com sucesso!" EOF`
### **Explicação:**
- `**stage: cleanup**`: Define que este job pertence ao estágio `cleanup`.
- `**needs: - test_postman - test_k6**`: Garante que este job só será executado após a conclusão de _ambos_ os estágios de teste (`test_postman` e `test_k6`).
- `**script:**`: Contém os comandos para limpar o ambiente Docker na EC2:
	- `**set -e**`: Garante que o script sairá imediatamente se qualquer comando falhar.
	- **Configuração da Chave SSH e** `**known_hosts**`: (Mesmos passos do `setup_test_env` para garantir a conectividade).
	- **Execução de Comandos Remotos (**`**ssh << 'EOF' ... EOF**`**):** Todos os comandos dentro do bloco `EOF` são executados na instância EC2:
		- `**set -e**`: Garante que qualquer falha dentro deste bloco remoto aborte a execução.
		- `**docker stop \$(docker ps -aq) || true**`: Para todos os contêineres em execução. O `|| true` garante que o comando não falhe se não houver contêineres para parar.
		- `**docker rm \$(docker ps -aq) || true**`: Remove todos os contêineres parados.
		- `**docker rmi \$(docker images -aq) || true**`: Remove todas as imagens Docker.
		- `**docker volume prune -f || true**`: Remove todos os volumes Docker não utilizados.
		- `**docker network prune -f || true**`: Remove todas as redes Docker não utilizadas.
		- `**echo "Ambiente Docker limpo com sucesso!"**`: Mensagem de conclusão.
### **Considerações:**
- Este estágio remove apenas os **recursos Docker** da EC2. A instância EC2 em si não é encerrada por este pipeline. Se você precisar destruir a infraestrutura da EC2 após os testes, você precisaria de um job adicional que execute `terraform destroy`.
---
## 9. Implantação (`deploy`)
### **Nome da Página:** `9. Implantação (deploy)`
### **Conteúdo Sugerido:**
O estágio `deploy` é responsável pela **implantação final da aplicação em um ambiente de produção** (ou similar) após todas as validações terem sido bem-sucedidas.
### **Objetivo:**
- Implantar a versão mais recente da aplicação nos serviços de produção (neste caso, atualizando um serviço AWS ECS).
### **Dependências:**
- `**test_postman**`: Necessita que os testes do Postman tenham sido concluídos.
- `**test_k6**`: Necessita que os testes de carga com k6 tenham sido concluídos.
### **Configuração do Job:**
YAML
`deploy: stage: deploy needs: - test_postman - test_k6 script: - aws ecs update-service --cluster my-cluster --service my-service --force-new-deployment when: manual # Corrigido`
### **Explicação:**
- `**stage: deploy**`: Define que este job pertence ao estágio `deploy`.
- `**needs: - test_postman - test_k6**`: Garante que este job só será executado após a conclusão de _ambos_ os estágios de teste (`test_postman` e `test_k6`), assegurando que a implantação só ocorrerá se a qualidade for validada.
- `**script:**`: Contém o comando para realizar a implantação:
	- `**aws ecs update-service --cluster my-cluster --service my-service --force-new-deployment**`: Este comando da **AWS CLI** força uma nova implantação no serviço ECS especificado (`my-service` dentro de `my-cluster`). Isso fará com que o ECS puxe a imagem mais recente (normalmente a `:latest` que você enviou no estágio `build`) e inicie novas tarefas com essa imagem.
- `**when: manual**`: Esta é uma configuração crucial. Significa que o job `deploy` **não será executado automaticamente**. Ele aparecerá no pipeline do GitLab como um botão "Play" e precisará ser acionado manualmente por um usuário autorizado. Isso é uma boa prática para deploys em produção, dando controle sobre quando a nova versão vai ao ar.
### **Critérios de Sucesso:**
- O comando `aws ecs update-service` deve ser executado com sucesso, indicando que a implantação foi iniciada ou concluída com êxito no ECS.
---
## 10. Ferramentas Utilizadas no Pipeline
### **Nome da Página:** `10. Ferramentas Utilizadas no Pipeline`
### **Conteúdo Sugerido:**
Este pipeline de CI/CD utiliza uma variedade de ferramentas e tecnologias para automatizar o processo de desenvolvimento, teste e implantação da Cinema API. Abaixo estão as principais ferramentas e seus papéis:
- **GitLab CI/CD**: A plataforma central para orquestrar e executar todo o pipeline. Define os estágios, jobs, dependências e as regras de execução.
- **Maven**: Ferramenta de automação de _build_ para projetos Java. Utilizado para compilar o código-fonte da Cinema API e executar seus testes unitários e de integração.
	- **Imagens Docker**: `maven:3.8.6-openjdk-17`
- **Docker**: Tecnologia de contêineres utilizada para empacotar a aplicação em uma imagem leve e portátil. O Docker permite isolar a aplicação e suas dependências, garantindo que ela funcione de forma consistente em diferentes ambientes.
	- **Imagens Docker**: `docker:24`, `docker:24-dind` (Docker-in-Docker para construir imagens dentro do pipeline).
- **Docker Hub**: Repositório de imagens Docker onde a imagem da Cinema API é armazenada e de onde é puxada para os ambientes de teste e produção.
- **Terraform**: Ferramenta de Infrastructure as Code (IaC) da HashiCorp. Utilizado para provisionar e gerenciar a infraestrutura na AWS (ex: instâncias EC2) de forma automatizada e idempotente.
	- **Imagens Docker**: `hashicorp/terraform:1.6.6`
- **AWS (Amazon Web Services)**: Provedor de nuvem que hospeda a infraestrutura da aplicação (EC2) e, em um ambiente de deploy, serviços como ECS (Elastic Container Service) para orquestração de contêineres.
- **SSH (Secure Shell)**: Protocolo de rede criptografado utilizado para acesso seguro à instância EC2 de teste e execução de comandos remotos.
- **SCP (Secure Copy Protocol)**: Protocolo de rede para transferência segura de arquivos entre o _runner_ do GitLab e a instância EC2.
- **Docker Compose**: Ferramenta para definir e executar aplicações Docker multi-contêineres. Utilizado para orquestrar a subida da aplicação e seus serviços dependentes no ambiente de teste da EC2.
- **Postman / Newman**: Postman é uma plataforma popular para desenvolvimento e teste de APIs. Newman é o executor de linha de comando do Postman, permitindo a automação dos testes funcionais e de integração da API dentro do pipeline.
	- **Imagens Docker**: `postman/newman`
- **k6**: Ferramenta de código aberto para testes de carga e performance, escrita em Go e controlada via JavaScript. Utilizada para simular tráfego de usuários e avaliar a resiliência e o desempenho da API.
	- **Imagens Docker**: `grafana/k6`
- **AWS CLI (Command Line Interface)**: Conjunto de ferramentas de linha de comando para interagir com os serviços da Amazon Web Services. Utilizado no estágio de deploy para forçar uma nova implantação no AWS ECS.