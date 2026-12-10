# PUT vs. PATCH: A Diferença Semântica dos Métodos HTTP
A principal distinção entre os métodos HTTP `PUT` e `PATCH` reside em sua **semântica** e no impacto que eles têm sobre a idempotência da API. Compreender essa diferença é crucial para projetar APIs RESTful robustas e previsíveis.
### **O Método PUT**
O `PUT` é um método que lida com a **substituição completa** de um recurso.
- **Idempotência:** O `PUT` é **idempotente por definição**.
- **Significado:** O cliente envia a representação completa e final do recurso, dizendo ao servidor: "Substitua o recurso neste URI por exatamente o que estou enviando."
- **Efeito:** Se você repetir a mesma requisição `N` vezes, o estado final do recurso será sempre o mesmo, pois cada requisição sobrescreve o estado anterior com a representação enviada.
- **Exemplo:**HTTP
    
	`PUT /users/123 Content-Type: application/json { "nome": "Ana", "email": "ana@example.com" }`
    
	Reenviar esta requisição 10 vezes não altera o resultado. O recurso `/users/123` continuará com `nome="Ana"` e `email="ana@example.com"`, independentemente de quantas vezes a operação seja repetida.
    
### **O Método PATCH**
O `PATCH` é um método que aplica **mudanças parciais** a um recurso existente.
- **Idempotência:** A idempotência do `PATCH` **depende do conteúdo do** _**patch**_, não do método em si.
- **Significado:** O cliente envia apenas as instruções para modificar partes específicas de um recurso, sem precisar enviar a representação completa.
- **Efeito:**
	- **Idempotente:** Se o _patch_ descreve uma operação determinística ("defina o status para 'ativo'"), cada repetição resulta no mesmo estado final após a primeira execução.
	- **Não Idempotente:** Se o _patch_ descreve uma operação incremental ou relativa ("adicione 10 ao saldo"), cada repetição altera o estado do recurso de forma cumulativa.
- **Exemplo Idempotente:**HTTP
    
	`PATCH /users/123 Content-Type: application/json { "status": "ativo" }`
    
	Repetir essa requisição não muda nada depois da primeira vez.
    
- **Exemplo Não Idempotente:**HTTP
    
	`PATCH /users/123 Content-Type: application/json { "op": "increment", "path": "/saldo", "value": 10 }`
    
	Cada repetição adiciona `+10` ao saldo, tornando a operação não idempotente. A idempotência é uma responsabilidade do _design_ da API e do corpo da requisição.
    
### **Tabela Resumo**
|   |   |   |
|---|---|---|
|Método|Idempotência|Motivo|
|**PUT**|**Sempre**|Substituição completa: o resultado final é sempre o mesmo, independentemente de repetições.|
|**PATCH**|**Depende**|Aplica mudanças parciais. A idempotência é determinada pelo conteúdo da requisição (`JSON Patch`, por exemplo). Pode ser determinístico (idempotente) ou relativo (não idempotente).|
### **Detalhes Adicionais**
- **Uso de** `**PUT**`**:** É ideal para atualizações que substituem completamente o recurso, garantindo que o estado do servidor corresponda exatamente ao que o cliente enviou. É o método preferido para atualizações que exigem a integridade completa do recurso, evitando inconsistências.
- **Uso de** `**PATCH**`**:** É mais eficiente para atualizações parciais, especialmente em recursos grandes, pois evita o envio de todo o objeto. O tipo de conteúdo mais comum para `PATCH` é o `application/json-patch+json`, que define uma série de operações (como adicionar, remover, substituir) para serem aplicadas ao documento JSON.
- **Erro Comum:** Muitos desenvolvedores usam o `PUT` para atualizações parciais por engano, tratando-o como um `PATCH`. Isso viola a semântica do protocolo HTTP e pode levar a problemas de idempotência e comportamento inesperado. A recomendação é sempre seguir a semântica definida na especificação HTTP (RFC 7231 e RFC 5789).