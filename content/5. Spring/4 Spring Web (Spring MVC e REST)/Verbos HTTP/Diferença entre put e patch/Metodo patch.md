O método HTTP `PATCH` é usado para aplicar modificações parciais a um recurso existente. Ele é distinto do método `PUT`, que substitui um recurso completo. Aqui estão os principais pontos sobre o `PATCH`:
### Características do `PATCH`
1. **Finalidade**:
	- **Modificação Parcial**: `PATCH` é utilizado quando você precisa atualizar parcialmente um recurso, em vez de substituir o recurso inteiro.
2. **Idempotência**:
	- **Não Idempotente**: Em teoria, `PATCH` não é idempotente. Isso significa que aplicar a mesma solicitação `PATCH` várias vezes pode resultar em diferentes estados. Contudo, na prática, se a implementação for feita corretamente, ele pode se comportar de maneira idempotente.
3. **Corpo da Solicitação**:
	- **Conteúdo**: O corpo da solicitação `PATCH` contém a descrição das mudanças a serem aplicadas ao recurso. Pode ser representado em formatos como JSON Patch ou XML Patch.
	- **Formato**: Pode variar, mas JSON Patch (definido pela RFC 6902) é um dos mais comuns. Um documento JSON Patch é um array de operações, cada uma especificando uma mudança.
4. **Uso Típico**:
	- **Atualizações Parciais**: Quando você precisa atualizar apenas algumas propriedades de um recurso sem tocar nas outras.
	- **Exemplo**: Atualizar o endereço de um usuário sem modificar outras informações do usuário.
### Exemplo de Uso
### JSON Patch
Aqui está um exemplo de uma solicitação `PATCH` usando JSON Patch:
**Requisição HTTP**:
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
**Resposta HTTP**:
```
http
```
```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id": 123,
  "name": "John Doe",
  "email": "new.email@example.com",
  "phone": "123-456-7890"
}
```
### Explicação:
- **Operação** `**replace**`: Atualiza o valor do campo `email` para "new.email@example.com".
- **Operação** `**add**`: Adiciona um novo campo `phone` com o valor "123-456-7890".
### Quando Usar `PATCH`?
- **Eficiência**: Quando você deseja economizar largura de banda enviando apenas as mudanças necessárias, em vez de enviar o recurso completo.
- **Controle Fino**: Quando você precisa de um controle mais granular sobre as atualizações dos recursos.
- **Manutenção de Estado**: Quando a aplicação requer a manutenção de partes específicas do estado do recurso sem modificações completas.
### Comparação com Outros Métodos
- **PUT**: Substitui o recurso inteiro com o payload fornecido. Útil para atualizações completas.
- **POST**: Cria um novo recurso ou, em alguns casos, pode ser usado para operações de atualização não idempotentes.
- **PATCH**: Aplica mudanças parciais ao recurso, ideal para atualizações específicas.
### Conclusão
O método `PATCH` é uma ferramenta poderosa para atualizações parciais de recursos em APIs RESTful. Ele proporciona flexibilidade e eficiência ao permitir que apenas as mudanças necessárias sejam enviadas e aplicadas, em vez de substituir o recurso completo.