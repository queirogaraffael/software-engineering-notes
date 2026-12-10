[[Route 53 — Domínios, Hosted Zones, Name Servers e Subdomínios]]
## O que é DNS?
O **DNS (Domain Name System)** é um sistema distribuído responsável por traduzir nomes de domínio em endereços IP.
Em vez de acessar um servidor através de um endereço como:
```
44.201.15.200
```
o usuário acessa:
```
www.meusite.com
```
O DNS encontra automaticamente o endereço IP correspondente.
### Analogia
O DNS funciona como uma lista telefônica da Internet.
- Você conhece o nome da pessoa.
- A lista telefônica informa o número.
- O DNS faz exatamente isso com domínios e IPs.
---
# Como funciona uma consulta DNS
Quando um usuário acessa:
```
www.exemplo.com
```
o processo ocorre da seguinte forma:
1. O navegador pergunta ao resolvedor DNS qual é o IP do domínio.
2. Caso não esteja em cache, o resolvedor consulta os servidores DNS.
3. O servidor autoritativo retorna o endereço IP.
4. O navegador estabelece conexão com o servidor utilizando esse IP.
Todo esse processo normalmente ocorre em poucos milissegundos.
---
# O que é o Amazon Route 53?
O **Amazon Route 53** é o serviço de DNS da AWS.
Além de resolver nomes de domínio, ele oferece recursos avançados como:
- Registro de domínios
- Gerenciamento de zonas DNS
- Balanceamento de tráfego
- Health Checks
- Failover automático
- Políticas inteligentes de roteamento
- DNS híbrido entre AWS e ambientes on-premises
O nome **Route 53** faz referência à porta **53**, utilizada pelos protocolos DNS (UDP e TCP).
---
# Componentes do Route 53
O Route 53 possui três grandes funcionalidades:
## 1. Domain Registration
Permite comprar e registrar domínios diretamente pela AWS.
Exemplos:
- meusite.com
- empresa.com.br
- api.minhaempresa.com
A AWS também gerencia a renovação e configuração do domínio.
---
## 2. DNS Service
É responsável por responder consultas DNS.
Você cria registros apontando seu domínio para:
- EC2
- Elastic Load Balancer
- CloudFront
- API Gateway
- S3 Website
- Elastic Beanstalk
- Endereços IP
- Outros serviços
---
## 3. Health Checks
Monitora a saúde dos seus serviços.
Caso um servidor fique indisponível, o Route 53 pode automaticamente enviar os usuários para outro servidor saudável.
---
# Hosted Zone
Uma **Hosted Zone** é um conjunto de registros DNS para um domínio.
Exemplo:
Domínio:
```
empresa.com
```
Dentro da Hosted Zone podem existir registros como:
```
www.empresa.com
api.empresa.com
blog.empresa.com
mail.empresa.com
```
Cada registro possui suas próprias configurações.
---
# Tipos de Registros DNS
## A Record
Aponta um domínio para um endereço IPv4.
Exemplo:
```
www.site.com
↓
54.12.45.100
```
---
## AAAA Record
Mesmo conceito do registro A, porém utilizando IPv6.
---
## CNAME
Cria um apelido para outro domínio.
Exemplo:
```
api.site.com
↓
backend.site.com
```
O CNAME nunca aponta diretamente para um IP.
---
## MX Record
Define qual servidor receberá os e-mails do domínio.
---
## TXT Record
Armazena informações em formato texto.
Muito utilizado para:
- Verificação de domínio
- SPF
- DKIM
- Segurança de e-mail
---
## NS Record
Define quais servidores DNS são responsáveis por um domínio.
---
## SOA Record
Contém informações administrativas da zona DNS.
Inclui:
- servidor principal
- responsável pela zona
- número da versão
- tempos de atualização
---
# TTL (Time To Live)
O TTL define quanto tempo uma resposta DNS poderá permanecer armazenada em cache.
Exemplo:
TTL = 60 segundos
Durante esse período, os resolvedores reutilizam a resposta armazenada sem consultar novamente o servidor DNS.
## TTL pequeno
Vantagens:
- Mudanças propagam rapidamente.
- Ideal para migrações.
Desvantagens:
- Mais consultas DNS.
- Maior custo e maior carga.
---
## TTL grande
Vantagens:
- Menos consultas DNS.
- Melhor desempenho.
Desvantagens:
- Alterações demoram mais para serem percebidas.
---
# CNAME vs Alias
## CNAME
Cria um apelido para outro domínio.
Exemplo:
```
api.site.com
↓
backend.site.com
```
Limitações:
- Não pode ser usado no domínio raiz (zone apex), como `empresa.com`.
- Deve apontar para outro nome de domínio.
---
## Alias Record (AWS)
O **Alias Record** é uma extensão criada pela AWS.
Ele permite apontar diretamente para recursos AWS, como:
- Elastic Load Balancer (ELB)
- CloudFront
- API Gateway
- S3 Website
- Global Accelerator
- Outra Hosted Zone do Route 53
### Vantagens
- Pode ser utilizado no domínio raiz.
- Atualiza automaticamente quando o recurso muda de IP.
- Consultas para diversos serviços AWS não geram cobrança adicional de DNS.
Na AWS, sempre que possível, prefira **Alias** para apontar para recursos da própria plataforma.
---
# Routing Policies
As Routing Policies determinam como o Route 53 responde às consultas DNS.
---
# 1. Simple Routing
A política mais simples.
Um domínio aponta para um único destino.
```
cliente
↓
Route 53
↓
Servidor A
```
Uso comum:
- Aplicações pequenas
- Apenas um servidor
Não oferece balanceamento nem failover.
---
# 2. Weighted Routing
Distribui o tráfego de acordo com pesos definidos.
Exemplo:
Servidor A
Peso: 80
Servidor B
Peso: 20
Aproximadamente 80% das requisições vão para A e 20% para B.
Muito utilizado para:
- Testes A/B
- Migração gradual
- Implantações Canary
---
# 3. Latency Routing
Direciona o usuário para a região AWS que oferece menor latência.
Exemplo:
Usuário no Brasil:
→ São Paulo
Usuário na Europa:
→ Frankfurt
O objetivo é reduzir o tempo de resposta.
---
# 4. Failover Routing
Possui dois destinos:
- Primário
- Secundário
Enquanto o primário estiver saudável, todo o tráfego será enviado para ele.
Caso falhe, o Route 53 redireciona automaticamente para o secundário.
Muito utilizado em planos de Disaster Recovery (DR).
---
# 5. Geolocation Routing
Roteia usuários de acordo com sua localização geográfica.
Exemplo:
Brasil
↓
Servidor Brasil
Estados Unidos
↓
Servidor EUA
Europa
↓
Servidor Europa
É útil para:
- Conteúdo localizado
- Restrições legais
- Idiomas diferentes
---
# 6. Geoproximity Routing
Semelhante ao Geolocation, mas baseado na distância física entre o usuário e os recursos.
Também permite utilizar um parâmetro chamado **Bias**, que expande ou reduz a área de influência de determinada região.
É bastante útil quando se deseja controlar a distribuição de usuários entre diferentes regiões sem depender exclusivamente da menor latência.
---
# 7. IP-based Routing
O Route 53 decide o destino utilizando o endereço IP de origem do cliente.
Permite criar regras baseadas em blocos de IP (CIDR).
É útil quando é necessário controlar o roteamento com base na rede do cliente, independentemente de sua localização geográfica.
---
# 8. Multi-Value Routing
Permite retornar vários registros para o mesmo domínio.
Cada registro possui seu próprio Health Check.
O Route 53 retorna apenas os destinos considerados saudáveis.
Diferente de um Load Balancer, o balanceamento ocorre apenas no nível do DNS e não há distribuição inteligente das conexões.
---
# Health Checks
Os Health Checks monitoram continuamente a disponibilidade dos recursos.
Eles podem verificar:
- HTTP
- HTTPS
- TCP
O Route 53 realiza verificações periódicas e determina se um endpoint está saudável ou indisponível.
Os resultados podem ser utilizados para:
- Failover
- Multi-Value Routing
- Monitoramento
- Alta disponibilidade
---
# Domínios registrados fora da AWS
Mesmo que o domínio tenha sido registrado em outro provedor (como GoDaddy, Registro.br ou Cloudflare Registrar), é possível utilizar o Route 53 apenas como serviço DNS.
Basta alterar os **Name Servers (NS)** do registrador para os servidores fornecidos pela Hosted Zone do Route 53.
Após a propagação, todas as consultas DNS do domínio passarão a ser respondidas pelo Route 53.
---
# Route 53 Resolver e DNS Híbrido
Em ambientes híbridos, parte da infraestrutura pode estar na AWS e parte em um data center local (on-premises).
O **Route 53 Resolver** permite integrar esses ambientes para que a resolução de nomes funcione em ambos os sentidos.
Ele utiliza dois tipos principais de endpoints:
### Inbound Endpoint
Permite que servidores locais consultem registros DNS hospedados na AWS.
Exemplo:
```
Data Center
↓
Consulta DNS
↓
Route 53 na AWS
```
---
### Outbound Endpoint
Permite que recursos da AWS consultem servidores DNS do ambiente on-premises.
Exemplo:
```
EC2
↓
Consulta DNS
↓
Servidor DNS local
```
Esse modelo elimina a necessidade de manter zonas DNS duplicadas e facilita a comunicação entre ambientes híbridos.
---
# Resumo
O Amazon Route 53 é muito mais do que um simples serviço de DNS. Além de traduzir nomes de domínio para endereços IP, ele oferece recursos avançados de roteamento de tráfego, monitoramento de disponibilidade e integração entre ambientes na nuvem e on-premises.
Os principais conceitos incluem:
- DNS traduz nomes de domínio em endereços IP.
- Hosted Zones armazenam os registros DNS de um domínio.
- TTL controla por quanto tempo respostas DNS permanecem em cache.
- Alias Records são uma extensão da AWS para apontar domínios diretamente para serviços AWS.
- As Routing Policies permitem distribuir o tráfego de diferentes formas (Simple, Weighted, Latency, Failover, Geolocation, Geoproximity, IP-based e Multi-Value).
- Health Checks monitoram a disponibilidade dos recursos e podem ser usados para failover automático.
- O Route 53 também suporta domínios registrados em outros provedores e cenários híbridos por meio do Route 53 Resolver.