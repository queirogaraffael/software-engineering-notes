![[1. Engenharia de Software/attachments/daac9911-6731-442e-a470-93334d5b28e5/Attachments/Untitled.png|Untitled.png]]
### Expondo Portas
1. **Expor Portas no Dockerfile**: Use a instrução `EXPOSE` no seu `Dockerfile` para indicar que o contêiner vai ouvir nas portas especificadas. Isso não publica a porta, mas serve como uma forma de documentação.
    
	```
	EXPOSE 8080
	```
    
2. **Publicar Portas com** `**docker run**`: Use a opção `p` ou `-publish` com o comando `docker run` para mapear portas do contêiner para portas do host.
    
	```bash
	docker run -p <porta_host>:<porta_container> <nome_imagem>
	```
    
	Por exemplo, para mapear a porta 8080 no contêiner para a porta 80 no host:
    
	```bash
	docker run -p 80:8080 minha-imagem
	```
    
	Isso significa que você pode acessar o serviço rodando na porta 8080 dentro do contêiner através da porta 80 na sua máquina host.
    
3. **Especificar Múltiplas Portas**: Você pode expor várias portas repetindo a opção `p`.
    
	```bash
	docker run -p 8080:8080 -p 443:443 minha-imagem
	```
    
4. **Publicar Todas as Portas Expostas**: Use `P` ou `-publish-all` para mapear todas as portas expostas para portas aleatórias no host.
    
	```bash
	docker run -P minha-imagem
	```
    
	Você pode verificar quais portas estão mapeadas usando:
    
	```bash
	docker ps
	```
    
### Exemplo
Suponha que você tenha uma aplicação Spring Boot rodando na porta 8080 dentro de um contêiner. Para acessá-la a partir da sua máquina host na porta 80:
1. Construa sua imagem Docker:
    
	```bash
	docker build -t minha-aplicacao-spring .
	```
    
2. Rode seu contêiner Docker com o mapeamento de portas:
    
	```bash
	docker run -p 80:8080 minha-aplicacao-spring
	```
    
Agora, você pode acessar sua aplicação Spring Boot navegando para `http://localhost` na sua máquina host.