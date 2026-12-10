[[Metodo patch]]
As diferenças entre os métodos HTTP `PUT` e `PATCH` são importantes para entender como realizar atualizações em recursos de uma API RESTful. Aqui está um resumo detalhado das distinções principais:
### PUT
1. **Finalidade**:
	- **Substituição Completa**: O método `PUT` é utilizado para criar ou substituir completamente um recurso no URI especificado. Se o recurso já existe, ele é substituído pelos dados fornecidos na solicitação. Se não existe, um novo recurso é criado.
2. **Idempotência**:
	- **Idempotente**: Fazer a mesma solicitação `PUT` várias vezes terá o mesmo efeito. O estado final do recurso será sempre o mesmo, independentemente de quantas vezes a solicitação for repetida.
3. **Corpo da Solicitação**:
	- **Conteúdo Completo**: O corpo da solicitação `PUT` deve conter a representação completa do recurso.
4. **URI de Destino**:
	- **URI Específico**: O URI especificado na solicitação `PUT` identifica o recurso a ser criado ou substituído.
5. **Uso Típico**:
	- **Atualização Completa**: Usado quando você precisa atualizar todos os campos de um recurso.
	- **Exemplo**: `PUT /api/users/123` com um corpo que inclui todos os detalhes do usuário.
### PATCH
1. **Finalidade**:
	- **Modificação Parcial**: O método `PATCH` é utilizado para aplicar mudanças parciais a um recurso existente. Não substitui o recurso completo, mas apenas os campos especificados.
2. **Idempotência**:
	- **Não Idempotente**: Em teoria, `PATCH` não é idempotente, pois aplicar a mesma solicitação várias vezes pode resultar em estados diferentes. Na prática, a idempotência pode ser alcançada dependendo da implementação.
3. **Corpo da Solicitação**:
	- **Mudanças Parciais**: O corpo da solicitação `PATCH` contém apenas as mudanças a serem aplicadas ao recurso. Pode ser representado em formatos como JSON Patch.
4. **URI de Destino**:
	- **URI Específico**: O URI especificado na solicitação `PATCH` identifica o recurso a ser modificado.
5. **Uso Típico**:
	- **Atualização Parcial**: Usado quando você precisa atualizar apenas alguns campos de um recurso.
	- **Exemplo**: `PATCH /api/users/123` com um corpo que inclui apenas os campos a serem modificados.
### Exemplos
### PUT
```
http
```
```
PUT /api/users/123
Content-Type: application/json
{
  "id": 123,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "phone": "123-456-7890"
}
```
- **Descrição**: Substitui o usuário com ID 123 com os dados fornecidos.
### PATCH
```
http
```
```
PATCH /api/users/123
Content-Type: application/json-patch+json
[
  { "op": "replace", "path": "/email", "value": "new.email@example.com" },
  { "op": "add", "path": "/phone", "value": "123-456-7890" }
]
```
- **Descrição**: Modifica apenas o campo `email` e adiciona o campo `phone` para o usuário com ID 123.
### Resumo das Diferenças
- **PUT**:
	- Substitui o recurso completo.
	- Idempotente.
	- Requer a representação completa do recurso.
	- Usado para atualizações completas.
- **PATCH**:
	- Aplica modificações parciais.
	- Não é necessariamente idempotente.
	- Requer apenas as mudanças a serem aplicadas.
	- Usado para atualizações específicas de partes do recurso.
Compreender essas diferenças ajuda a escolher o método adequado para operações de atualização em uma API RESTful, garantindo eficiência e precisão na manipulação de recursos.