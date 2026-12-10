### Problema
Migrar do cache em memória (Caffeine) para cache distribuído (Redis) para tornar a arquitetura mais escalável. A conexão continuava falhando e erros de serialização apareciam consistentemente sem uma causa raiz clara.
### Contexto
- Stack: Spring Boot, Redis, Docker, Jackson
- O objetivo era migrar do Caffeine para o Redis por escalabilidade
- O Spring Boot 3.x mudou o namespace das propriedades de configuração do Redis, as propriedades antigas não funcionam e são ignoradas silenciosamente
### O que tentei
- Investiguei a conexão Docker e a rede entre a API e o container
- Criei testes para isolar o problema, o que revelou um problema secundário: incompatibilidade do Jackson com algumas APIs de data/hora do Java (`java.time.*`)
- Resolvi o problema do Jackson/data, mas o problema principal persistia
- Busquei projetos similares no GitHub para comparar configurações
- Perguntei ao ChatGPT, que retornou a configuração desatualizada (`spring.redis.*`), já que isso foi logo após o lançamento do ChatGPT (~2 anos atrás) e os dados de treino dele refletiam as propriedades antigas do Spring Boot 2.x
### Solução
A causa raiz era o uso do namespace de propriedades depreciado. A configuração correta para o Spring Boot 3.x é:
```jsx
# Errado (Spring Boot 2.x)
spring.redis.host=localhost
spring.redis.port=6379
# Correto (Spring Boot 3.x)
spring.cache.type=redis
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=
cache.ttl=3600
```
Um desenvolvedor sênior identificou o problema em segundos quando pedi ajuda.
### Lição
Quando o problema envolver configuração de framework, vá direto à documentação oficial, não ao ChatGPT, não a projetos no GitHub, não ao Stack Overflow. LLMs têm data de corte no treinamento e retornam respostas desatualizadas com total confiança. A documentação é versionada. Quatro meses foram perdidos buscando em todo lugar, menos no único lugar que tinha a resposta correta.