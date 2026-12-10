## 1. Amazon CloudFront
O **Amazon CloudFront** é o serviço de **Content Delivery Network (CDN)** da AWS.
Seu principal objetivo é entregar conteúdo aos usuários com **baixa latência e alta velocidade**, utilizando uma rede global de pontos de presença chamados **Edge Locations**.
Em vez de o usuário acessar diretamente um servidor que pode estar fisicamente distante, o CloudFront tenta entregar o conteúdo a partir de uma Edge Location mais próxima.
### Exemplo
Imagine que sua aplicação esteja hospedada em um servidor na região `us-east-1`, nos Estados Unidos, mas seus usuários estejam no Brasil.
Sem CloudFront:
```
Usuário no Brasil
       |
       | Internet
       v
EC2 nos EUA
```
A requisição precisa viajar até os Estados Unidos.
Com CloudFront:
```
Usuário no Brasil
       |
       v
CloudFront Edge Location
       |
       | se necessário
       v
EC2 nos EUA
```
Isso pode reduzir bastante a latência, principalmente para conteúdos que podem ser armazenados em cache.
---
# 2. Como funciona o CloudFront
O CloudFront funciona basicamente como uma camada intermediária entre o usuário e o servidor que possui o conteúdo.
```
              AWS CloudFront
                   |
       +-----------+-----------+
       |           |           |
   Usuário A   Usuário B   Usuário C
       |
   Edge Location
       |
       v
     Origin
```
O servidor que fornece o conteúdo para o CloudFront é chamado de **Origin**.
O Origin pode ser, por exemplo:
- Amazon S3
- Application Load Balancer (ALB)
- EC2
- servidor HTTP externo
- outros serviços compatíveis
---
# 3. Edge Locations
As **Edge Locations** são pontos distribuídos globalmente onde o CloudFront pode armazenar temporariamente conteúdos em cache.
O objetivo é colocar o conteúdo mais próximo dos usuários.
Por exemplo:
```
             Origin
          us-east-1
              |
       +------+------+
       |             |
 Edge Location   Edge Location
   Brasil           Europa
       |             |
 Usuários BR     Usuários EU
```
O usuário normalmente se conecta ao ponto de presença mais adequado, reduzindo a distância que os dados precisam percorrer.
---
# 4. Cache no CloudFront
Uma das principais funcionalidades do CloudFront é o **caching**.
Imagine que 10.000 usuários solicitem:
```
/logo.png
```
Se o arquivo já estiver armazenado em cache na Edge Location, o CloudFront pode responder diretamente sem consultar o Origin novamente.
```
Usuário
   |
   v
CloudFront
   |
   | Cache Hit
   v
/logo.png
```
Isso é chamado de **Cache Hit**.
Quando o conteúdo não está disponível no cache:
```
Usuário
   |
   v
CloudFront
   |
   | Cache Miss
   v
Origin
```
O CloudFront busca o conteúdo no Origin e pode armazená-lo em cache para futuras requisições.
---
# 5. CloudFront com Amazon S3
Um dos usos mais comuns do CloudFront é utilizar um bucket **Amazon S3** como Origin.
Exemplo:
```
Usuário
   |
   v
CloudFront
   |
   v
S3 Bucket
```
Isso é muito útil para distribuir:
- imagens
- vídeos
- JavaScript
- CSS
- arquivos estáticos
- páginas HTML
- downloads
### Benefício
Imagine um site hospedado no S3.
Sem CloudFront:
```
Usuário no Brasil
       |
       v
       S3
```
Com CloudFront:
```
Usuário no Brasil
       |
       v
CloudFront
       |
       v
      S3
```
Se o conteúdo estiver em cache, o CloudFront pode entregá-lo diretamente da Edge Location.
---
# 6. CloudFront com ALB ou EC2
O CloudFront não precisa necessariamente utilizar S3 como Origin.
Também podemos ter:
```
Usuário
   |
   v
CloudFront
   |
   v
ALB
   |
   +------ EC2
   |
   +------ EC2
   |
   +------ EC2
```
Nesse cenário:
- CloudFront funciona como CDN;
- ALB distribui as requisições;
- EC2 executa a aplicação.
Isso é bastante comum em aplicações web.
### Exemplo
Uma aplicação pode ter:
```
www.exemplo.com
       |
       v
   CloudFront
       |
       v
      ALB
       |
   +---+---+
   |   |   |
  EC2 EC2 EC2
```
O CloudFront pode armazenar conteúdos que não precisam ser buscados constantemente no ALB, como arquivos estáticos.
---
# 7. CloudFront e conteúdo dinâmico
É importante entender que CloudFront não serve apenas para arquivos estáticos.
Ele também pode trabalhar com conteúdo dinâmico.
Por exemplo:
```
GET /products
GET /users
GET /orders
```
Essas requisições podem passar pelo CloudFront e chegar ao ALB/servidor de aplicação.
Porém, o comportamento de cache precisa ser configurado corretamente.
Conteúdo altamente dinâmico e personalizado normalmente não se beneficia tanto do cache quanto arquivos estáticos.
---
# 8. Geo Restriction
O CloudFront possui um recurso chamado **Geo Restriction**.
Ele permite controlar o acesso ao conteúdo com base na localização geográfica do usuário.
Existem duas estratégias principais:
### Allowlist
Permite acesso apenas para determinados países.
Exemplo:
```
Permitir:
Brasil
Portugal
Estados Unidos
```
Usuários de outros países não conseguem acessar o conteúdo.
### Blocklist
Bloqueia determinados países.
Exemplo:
```
Bloquear:
País A
País B
```
Os demais países podem acessar.
### Importante
Geo Restriction é baseado na localização geográfica associada ao endereço IP do usuário.
Ele não deve ser confundido com mecanismos completos de controle de acesso ou autenticação.
---
# 9. Cache Invalidation
Como o CloudFront mantém arquivos em cache, pode surgir um problema.
Imagine que você tenha:
```
site.js
```
O CloudFront armazenou uma versão antiga desse arquivo.
Você atualiza o arquivo no Origin:
```
site.js → versão nova
```
Mas o CloudFront ainda pode possuir a versão antiga em cache.
Uma forma de resolver isso é utilizar uma **Cache Invalidation**.
A invalidação solicita ao CloudFront que remova determinados objetos do cache.
Exemplo:
```
/images/logo.png
```
ou:
```
/*
```
O `/*` representa todos os objetos correspondentes.
Depois da invalidação, o CloudFront precisará buscar novamente o conteúdo no Origin quando necessário.
### Invalidation não é a mesma coisa que TTL
O **TTL (Time To Live)** determina por quanto tempo um objeto pode permanecer em cache.
A **Invalidation** permite remover o conteúdo do cache antes que o TTL expire.
---
# 10. CloudFront: visão geral da arquitetura
Uma arquitetura comum pode ser:
```
                    Usuários
                       |
                       v
                Amazon CloudFront
                       |
                 Edge Location
                       |
                       v
                     ALB
                       |
             +---------+---------+
             |         |         |
            EC2       EC2       EC2
```
Ou, para conteúdo estático:
```
                    Usuários
                       |
                       v
                Amazon CloudFront
                       |
                       v
                  Amazon S3
```
---
# 11. Amazon CloudFront x Amazon S3
É importante não confundir os papéis dos serviços.
### S3
É principalmente um serviço de **armazenamento de objetos**.
```
S3 → Armazena os arquivos
```
### CloudFront
É uma **CDN**.
```
CloudFront → Distribui os arquivos globalmente
```
Podemos utilizar os dois juntos:
```
S3
 |
 | Origin
 v
CloudFront
 |
 v
Usuários
```
---
# 12. AWS Global Accelerator
O **AWS Global Accelerator** é um serviço que melhora a disponibilidade e o desempenho de aplicações globais utilizando a rede global da AWS.
Ele fornece **IPs anycast estáticos** que direcionam o tráfego dos usuários para endpoints da aplicação.
Uma arquitetura simplificada:
```
Usuário
   |
   v
Global Accelerator
   |
   v
AWS Global Network
   |
   +------ ALB
   |
   +------ ALB
   |
   +------ EC2
```
O Global Accelerator pode direcionar os usuários para endpoints saudáveis e adequados.
---
# 13. O que são IPs Anycast?
O Global Accelerator fornece normalmente **dois endereços IP estáticos**.
Esses IPs são **Anycast**.
Isso significa que o mesmo endereço IP pode ser anunciado a partir de vários pontos da rede global da AWS.
O usuário é direcionado para o ponto de entrada mais adequado da infraestrutura global da AWS.
Simplificando:
```
                Global Accelerator
                 IP: 1.2.3.4
                      |
          +-----------+-----------+
          |                       |
     Ponto AWS A             Ponto AWS B
          |                       |
       Usuário A              Usuário B
```
O usuário não precisa conhecer os IPs dos servidores de aplicação.
---
# 14. Global Accelerator x CloudFront
Essa é uma comparação muito importante para provas da AWS.
## CloudFront
É principalmente uma **CDN**.
Seu grande diferencial é:
```
Cache + Edge Locations + distribuição de conteúdo
```
É especialmente útil para:
- imagens
- vídeos
- CSS
- JavaScript
- arquivos estáticos
- conteúdo web
- conteúdo que pode ser armazenado em cache
---
## Global Accelerator
Não é uma CDN tradicional.
Seu foco principal é:
```
Performance de rede
+
Disponibilidade
+
Failover
+
IPs estáticos
```
Ele utiliza a **rede global privada da AWS** para transportar o tráfego até a região apropriada.
---
# 15. Diferença fundamental
Podemos memorizar assim:
```
CloudFront
    ↓
"Quero entregar conteúdo rapidamente"
    ↓
CDN + Cache
```
Enquanto:
```
Global Accelerator
    ↓
"Quero melhorar o caminho da rede até minha aplicação"
    ↓
Rede global AWS + IPs estáticos + failover
```
---
# 16. CloudFront x Global Accelerator
|Característica|CloudFront|Global Accelerator|
|---|---|---|
|Tipo|CDN|Acelerador de rede|
|Cache|Sim|Não é seu objetivo|
|Edge Locations|Sim|Utiliza pontos de presença da AWS|
|IP estático|Não é o foco|Sim|
|Conteúdo estático|Excelente|Não é o foco|
|Conteúdo dinâmico|Sim|Sim|
|Melhoria de rede|Sim|Principal objetivo|
|Failover|Sim, dependendo da configuração|Forte recurso|
|Utiliza rede global AWS|Sim|Sim|
|S3 como Origin|Sim|Não é o caso de uso principal|
|ALB como endpoint|Sim|Sim|
|EC2 como endpoint|Pode ser Origin|Sim|
---
# 17. Exemplo prático de escolha
Imagine que você possui um site com muitas imagens:
```
Usuário
   |
   v
CloudFront
   |
   v
S3
```
CloudFront é uma ótima escolha porque pode armazenar as imagens em cache.
Agora imagine uma aplicação de alta disponibilidade:
```
Usuário
   |
   v
Global Accelerator
   |
   +------ ALB - Região A
   |
   +------ ALB - Região B
```
Se uma região apresentar problemas, o Global Accelerator pode direcionar o tráfego para outro endpoint saudável.
---
# 18. CloudFront e Global Accelerator juntos
Os serviços não são necessariamente concorrentes.
Em determinadas arquiteturas, eles podem ser utilizados juntos.
Por exemplo:
```
                    Usuários
                       |
                       v
                  CloudFront
                       |
                       v
              Global Accelerator
                       |
             +---------+---------+
             |                   |
          Região A            Região B
             |                   |
            ALB                 ALB
             |                   |
            EC2                 EC2
```
Cada serviço possui uma responsabilidade diferente.
CloudFront:
```
Cache e distribuição de conteúdo
```
Global Accelerator:
```
Aceleração e disponibilidade da conexão
```
---
# 19. Resumo para prova AWS SAA
### CloudFront
Lembre-se:
```
CloudFront = CDN
```
Principais conceitos:
- CDN global da AWS.
- Utiliza Edge Locations.
- Faz cache de conteúdo.
- Reduz latência.
- Pode utilizar S3 como Origin.
- Pode utilizar ALB/EC2 como Origin.
- Pode distribuir conteúdo estático e dinâmico.
- Permite Geo Restriction.
- Permite Cache Invalidation.
- TTL controla o tempo de permanência do conteúdo no cache.
### Global Accelerator
Lembre-se:
```
Global Accelerator = aceleração de rede global
```
Principais conceitos:
- Utiliza a rede global da AWS.
- Fornece IPs estáticos Anycast.
- Melhora a performance da conexão.
- Pode melhorar disponibilidade.
- Pode realizar failover entre endpoints.
- Pode trabalhar com ALB, NLB e outros endpoints suportados.
- Não deve ser confundido com uma CDN.
- Não tem como objetivo principal fazer cache de conteúdo.
## Regra mental para não confundir
Se a pergunta falar principalmente em:
**Cache, imagens, vídeos, arquivos estáticos, conteúdo web e distribuição global:**
```
CloudFront
```
Se falar principalmente em:
**IPs estáticos, melhoria de rota de rede, failover, disponibilidade global e aplicação dinâmica:**
```
Global Accelerator
```
Essa é a diferença central entre os dois serviços.