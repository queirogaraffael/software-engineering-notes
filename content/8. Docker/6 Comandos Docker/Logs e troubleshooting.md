- Visualizar logs de contêineres (`docker logs`)
- Monitorar processos e uso de recursos (`docker top`, `docker stats`)
  
  
# Logs e Troubleshooting no Docker
Este documento aborda os comandos essenciais para visualizar logs e monitorar o desempenho dos contêineres no Docker. Essas ferramentas são fundamentais para diagnosticar problemas, acompanhar a atividade dos contêineres e manter um ambiente saudável.
---
## 1. Visualizar Logs de Contêineres
### docker logs
- **Descrição:**
    
	O comando `docker logs` permite acessar as saídas padrão (stdout e stderr) de um contêiner. É útil para entender o comportamento da aplicação e identificar erros ou mensagens de depuração.
    
- **Exemplo de Uso:**
    
	```bash
	docker logs meu_container
	```
    
- **Opções Úteis:**
	- `f` ou `-follow`: Acompanha os logs em tempo real.
        
		```bash
		docker logs -f meu_container
		```
        
	- `-tail`: Exibe as últimas linhas dos logs.
        
		```bash
		docker logs --tail 50 meu_container
		```
        
---
## 2. Monitorar Processos e Uso de Recursos
### docker top
- **Descrição:**
    
	Exibe os processos em execução dentro de um contêiner, semelhante ao comando `top` do Linux, permitindo identificar quais processos estão consumindo recursos.
    
- **Exemplo de Uso:**
    
	```bash
	docker top meu_container
	```
    
### docker stats
- **Descrição:**
    
	Fornece informações em tempo real sobre o uso de recursos dos contêineres, como CPU, memória, rede e I/O. É uma ferramenta poderosa para monitorar a performance e identificar possíveis gargalos.
    
- **Exemplo de Uso:**
    
	```bash
	docker stats meu_container
	```
    
	_Também é possível monitorar todos os contêineres ativos executando o comando sem especificar um contêiner._
    
---
## Conclusão
Dominar os comandos de logs e troubleshooting no Docker é fundamental para manter a integridade e a performance do ambiente. Ao utilizar:
- `**docker logs**`, você obtém uma visão detalhada dos eventos e mensagens geradas pela aplicação, auxiliando na identificação de problemas e no monitoramento de atividades.
- `**docker top**` e `**docker stats**`, você monitora os processos internos e o consumo de recursos dos contêineres, permitindo ajustes finos para otimizar o desempenho.
Essas práticas de monitoramento e depuração são essenciais para resolver problemas rapidamente, manter a estabilidade do ambiente e garantir a operação eficiente das aplicações em contêineres.