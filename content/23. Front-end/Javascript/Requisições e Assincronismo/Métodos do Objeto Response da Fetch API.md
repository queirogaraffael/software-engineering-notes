Ao fazer uma requisição com a `fetch()` API, o primeiro passo é receber o objeto `**Response**`. Esse objeto não contém diretamente os dados que você precisa (como JSON ou texto), mas sim os métodos para extraí-los.
Todos esses métodos **retornam uma Promise** e devem ser chamados com `await` para que você possa acessar o conteúdo da resposta.
---
### Principais Métodos para Extração de Dados
### 1. `.json()`
Este é o método mais comum. Ele é usado para analisar o corpo da resposta como **JSON** e transformá-lo em um objeto JavaScript.
```jsx
const jsonData = await response.json();
```
**Quando usar:** Para a grande maioria das APIs REST que retornam dados estruturados.
---
### 2. `.text()`
Este método lê a resposta e a retorna como uma **string de texto**.
```jsx
const textData = await response.text();
```
**Quando usar:** Quando a resposta da API é um texto puro, como um arquivo de log, um `HTML` ou um `XML` simples.
---
### 3. `.blob()`
Este método cria um objeto `Blob` a partir do corpo da resposta. Um `Blob` ("Binary Large Object") é um tipo de arquivo binário imutável.
```jsx
const blobData = await response.blob();
```
**Quando usar:** Para lidar com arquivos binários, como imagens, PDFs ou vídeos.
---
### 4. `.formData()`
Este método lê a resposta e a retorna como um objeto `FormData`.
```jsx
const formData = await response.formData();
```
**Quando usar:** Raramente, quando a resposta é um formato `multipart/form-data`, geralmente enviado por formulários HTML.
---
### 5. `.arrayBuffer()`
Este método retorna o corpo da resposta como um `ArrayBuffer`, que é uma representação binária e de baixo nível dos dados.
```jsx
const bufferData = await response.arrayBuffer();
```
**Quando usar:** Para lidar com dados binários de forma mais detalhada, como streaming de arquivos grandes ou manipulação direta de dados de imagem.
---
### Exemplo de Uso Prático
Aqui está um exemplo completo mostrando como você obteria a resposta e usaria os métodos para extrair os dados.
```jsx
async function buscarDadosDaApi() {
  const response = await fetch('/api/dados');
  // Para dados JSON
  const dados = await response.json();
  console.log("Dados JSON:", dados);
  // NOTA IMPORTANTE: Você só pode consumir o corpo da resposta uma vez.
  // Os exemplos abaixo não funcionariam no mesmo objeto 'response'.
  // Para fins didáticos, imagine que cada um é uma nova requisição.
  
  // Para texto
  // const texto = await response.text();
  // Para dados binários (como uma imagem)
  // const imagem = await response.blob();
}
```
**Ponto importante:** O corpo de um objeto `Response` só pode ser consumido uma única vez. Se você tentar chamar `response.json()` e depois `response.text()` no mesmo objeto, o segundo método irá falhar.