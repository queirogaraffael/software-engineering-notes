O ecossistema Spring oferece soluções robustas para executar lógicas de negócio em segundo plano, seja em intervalos de tempo definidos ou para processar grandes volumes de dados de forma resiliente. As duas principais ferramentas para isso são o **Spring Scheduling** e o **Spring Batch**.
## Spring Scheduling (`@Scheduled`)
O Spring Scheduling é a maneira mais simples de agendar a execução de tarefas em uma aplicação Spring. Com uma única anotação, é possível fazer com que um método seja executado em intervalos fixos, em uma determinada data/hora ou de acordo com uma expressão "cron".
### Para que serve?
É ideal para tarefas recorrentes e de curta duração que precisam rodar em segundo plano, sem a necessidade de uma infraestrutura complexa.
- **Exemplos de uso:**
	- Gerar um relatório diário à meia-noite.
	- Limpar arquivos temporários a cada hora.
	- Verificar o status de um serviço a cada 5 minutos.
	- Enviar e-mails de notificação que estão em uma fila.
### Como funciona?
Basta habilitar o agendamento na sua aplicação com a anotação `@EnableScheduling` e anotar o método desejado com `@Scheduled`, especificando quando ele deve rodar.
Java
`@Component public class TarefaAgendada { // Roda 5 segundos após a conclusão da última execução @Scheduled(fixedDelay = 5000) public void verificarStatus() { System.out.println("Verificando status do serviço..."); } // Roda a cada 2 minutos, independentemente da duração da execução anterior @Scheduled(fixedRate = 120000) public void gerarRelatorioSimples() { System.out.println("Gerando relatório simples..."); } // Roda todos os dias às 4 da manhã usando uma expressão cron @Scheduled(cron = "0 0 4 * * ?") public void limparCacheDiario() { System.out.println("Limpando cache diário."); } }`
---
## Spring Batch
O Spring Batch é um framework completo e robusto, projetado para desenvolver aplicações que processam grandes volumes de dados em lote (batch processing). Ele oferece uma arquitetura resiliente, com funcionalidades prontas para reprocessamento, paralelização, controle de transações e logging.
### Para que serve?
É a escolha ideal para tarefas complexas de ETL (Extração, Transformação e Carga) e processamento de dados em massa que precisam ser confiáveis e tolerantes a falhas.
- **Exemplos de uso:**
	- Processar um arquivo CSV com milhões de registros, validando cada linha e salvando os dados em um banco de dados.
	- Ler dados de um banco de dados, transformá-los de acordo com regras de negócio complexas e gerar um arquivo de relatório.
	- Migrar grandes volumes de dados de um sistema legado para um novo sistema.
### Arquitetura Básica
O Spring Batch é baseado em conceitos-chave:
1. **Job**: Representa o processo em lote como um todo (ex: "Processar Faturamento Mensal").
2. **Step**: Um `Job` é composto por um ou mais `Steps`. Cada `Step` representa uma fase do processo (ex: "Ler arquivo de vendas", "Calcular impostos", "Salvar no banco").
3. **ItemReader**: Componente que lê os dados de uma fonte (arquivo, banco de dados, etc.), um item por vez.
4. **ItemProcessor**: Componente opcional que recebe um item lido pelo `Reader`, aplica uma lógica de negócio (transformação) e o envia para o `Writer`.
5. **ItemWriter**: Componente que recebe um "chunk" (um lote de itens já processados) e os escreve em um destino (outro arquivo, banco de dados, etc.).
O Spring Batch gerencia o ciclo de vida, garantindo que, se um `Job` falhar no meio do caminho (por exemplo, após processar 500 mil de 1 milhão de registros), ele possa ser reiniciado do ponto onde parou, sem reprocessar o que já foi feito.
---
### **Recursos e Guias Oficiais:**
- **Scheduling (Agendamento):**
	- Guia Oficial Spring.io: [Scheduling Tasks](https://spring.io/guides/gs/scheduling-tasks/)
	- Artigo Baeldung: [Spring @Scheduled](https://www.baeldung.com/spring-scheduled-tasks)
- **Batch (Processamento em Lote):**
	- Guia Oficial Spring.io: [Batch Processing](https://spring.io/guides/gs/batch-processing/)
	- Artigo Baeldung: [Introduction to Spring Batch](https://www.baeldung.com/introduction-to-spring-batch)