# O que é AJAX?
**AJAX**, que significa **Asynchronous JavaScript And XML** (JavaScript e XML Assíncronos), é uma técnica de desenvolvimento web que permite atualizar partes de uma página sem precisar recarregá-la completamente. Essa abordagem permite solicitar e receber dados de um servidor em segundo plano, o que significa que novos conteúdos podem ser exibidos sem interromper o que o usuário está fazendo. A essência do AJAX é criar uma experiência de usuário fluida e moderna, onde os dados são buscados e exibidos na página de forma contínua.
Para entender melhor, imagine que a página web é um restaurante. No modelo tradicional, para fazer um novo pedido, todos os clientes teriam que sair e entrar novamente. Com AJAX, um "garçom" (o próprio AJAX) vai até a "cozinha" (o servidor) buscar apenas o que foi solicitado, sem interromper a experiência dos outros clientes.
---
### **Modelo Tradicional vs. Modelo AJAX**
|   |   |   |
|---|---|---|
|Característica|Modelo Tradicional|Modelo AJAX|
|**Recarrega a página?**|Sim, completamente|Não, apenas partes específicas|
|**Experiência do usuário**|Interrompida|Contínua e fluida|
|**Tráfego de dados**|Alto (página completa)|Baixo (apenas dados necessários)|
---
### **O Objeto** `**XMLHttpRequest**`
O `**XMLHttpRequest**` (XHR) é o objeto JavaScript que serve como o "coração do AJAX". Ele é o "mensageiro" responsável por fazer a comunicação com o servidor, permitindo que você faça requisições HTTP sem recarregar a página.
### **Principais Métodos e Propriedades:**
- `**new XMLHttpRequest()**`: Cria uma nova instância do objeto `XMLHttpRequest`.
- `**open()**`: Configura a requisição, definindo o método (`GET` para solicitar dados), a URL e a configuração assíncrona (`true`).
- `**send()**`: Envia a requisição para o servidor, iniciando a comunicação.
- `**readyState**`: Indica o estado atual da requisição, com valores de 0 a 4.
- `**status**`: Retorna o código de status HTTP da resposta (ex: 200, 404).
- `**responseText**`: Contém o conteúdo da resposta do servidor como uma string de texto.
---
### **Ciclo de Vida da Requisição (**`**readyState**`**)**
A propriedade `**readyState**` age como um "placar" do processo da requisição.
- **0 - UNSENT**: O objeto foi criado, mas o método `open()` ainda não foi chamado.
- **1 - OPENED**: O método `open()` foi chamado. A conexão foi estabelecida.
- **2 - HEADERS_RECEIVED**: O método `send()` foi chamado e os cabeçalhos da resposta foram recebidos.
- **3 - LOADING**: A resposta está sendo recebida. O `responseText` pode conter dados parciais.
- **4 - DONE**: A operação foi concluída e a resposta está totalmente disponível.
---
### **Códigos de Status HTTP**
Os **códigos de status HTTP** são números de 3 dígitos que o servidor retorna para informar o resultado da requisição. No AJAX, eles são essenciais para saber se a operação foi bem-sucedida.
- **2xx - Sucesso**: A requisição foi processada com sucesso. O código `**200 OK**` é o mais comum, indicando que a requisição foi bem-sucedida e os dados foram retornados.
- **4xx - Erro do Cliente**: Indica que a requisição do lado do cliente contém um erro. O código `**404 Not Found**` significa que o recurso solicitado não foi encontrado.
- **5xx - Erro do Servidor**: Indica que ocorreu um erro no servidor. Por exemplo, `**500 Internal Server Error**` significa que houve um erro interno no servidor.
---
### **Fluxo Completo de uma Requisição AJAX**
O fluxo de uma requisição AJAX envolve várias etapas que ocorrem de forma **assíncrona**, permitindo que o usuário continue interagindo com a página enquanto os dados são processados.
1. **Evento Disparador**: Um evento do usuário (como um clique no botão ou a tecla Enter em um campo de texto) inicia a requisição AJAX.
2. **Criação da Requisição**: O JavaScript cria um objeto `XMLHttpRequest` e o configura (método, URL, cabeçalhos).
3. **Envio ao Servidor**: A requisição é enviada, e o navegador continua executando outras tarefas.
4. **Processamento no Servidor**: O servidor processa a requisição e prepara uma resposta.
5. **Recebimento da Resposta**: O navegador recebe a resposta e executa a função de _callback_ definida no evento `onreadystatechange`.
6. **Atualização da Interface**: O JavaScript processa os dados recebidos e atualiza apenas a parte relevante da página.
Todo esse processo acontece sem recarregar a página, proporcionando uma experiência mais fluida para o usuário.
---
### **Exemplo: Análise do Código de Consulta de CEP**
Vamos analisar o código JavaScript que implementa a funcionalidade de busca de CEP.
### **1. Referências dos Elementos**
O primeiro passo é estabelecer a conexão entre o código JavaScript e os elementos HTML. Usamos `document.getElementById()` para obter referências aos elementos com base em seus IDs.
```jsx
const cepInput = document.getElementById("cep");
const buscarBtn = document.getElementById("btn-buscar-cep");
const statusEl = document.getElementById("msg");
const enderecoEl = document.getElementById("endereco");
```
- `**const**`: Declara uma variável constante, garantindo que a referência ao elemento não seja modificada acidentalmente.
- `**document.getElementById()**`: Este método do objeto `document` busca e retorna o elemento que possui o `id` especificado.
### **2. Funções Auxiliares**
Para organizar e evitar repetição de código, criamos funções para tarefas comuns.
- `**setStatus(txt)**`: Exibe mensagens de status para o usuário.
```jsx
function setStatus(txt) {
  if (statusEl) statusEl.textContent = txt; // Atualiza o texto do elemento se ele existir
  else console.log("[STATUS]", txt); // Caso contrário, exibe no console
}
```
- `**setLoading(isLoading)**`: Controla o estado visual do botão de busca, fornecendo feedback ao usuário.
```jsx
function setLoading(isLoading) {
  if (!buscarBtn) return;
  buscarBtn.disabled = isLoading; // Desabilita o botão se estiver carregando
  buscarBtn.textContent = isLoading ? "Buscando..." : "Buscar CEP"; // Altera o texto do botão
}
```
### **3. A Função Principal** `**buscarCepXhttp()**`
Esta é a função central que orquestra todo o processo de requisição e resposta AJAX.
- **Preparação**: Obtém o valor do CEP e monta a URL da API do ViaCEP usando uma _template literal_.
```jsx
const cep = cepInput.value;
const url = `https://viacep.com.br/ws/${cep}/json`;
setStatus("Consultando...");
setLoading(true);
```
- **Criação e Configuração do XHR**:
```jsx
const xhttp = new XMLHttpRequest();
xhttp.open("GET", url, true);
xhttp.timeout = 10000; // Define um tempo limite de 10 segundos
```
- **Manipuladores de Eventos**: O `XMLHttpRequest` funciona com base em eventos. Nós "escutamos" esses eventos para saber o que está acontecendo com a nossa requisição.
	- `**onreadystatechange**`: Disparado sempre que a propriedade `readyState` muda. É aqui que verificamos se a requisição foi concluída e bem-sucedida.
	- `**onerror**`: Disparado quando ocorre um erro de rede.
	- `**ontimeout**`: Disparado se o tempo limite for atingido.
- **Envio da Requisição**:
```jsx
xhttp.send(); // Envia a requisição para o servidor
```
### **4. Processando a Resposta**
Dentro do `onreadystatechange`, a lógica trata a resposta do servidor.
```jsx
if (xhttp.readyState === 4) { // Requisição concluída
  setLoading(false);
  if (xhttp.status === 200) { // Sucesso (OK)
    try {
      const data = JSON.parse(xhttp.responseText); // Converte JSON para objeto
      if (data.erro) {
        setStatus("CEP não encontrado.");
      } else {
        setStatus("Endereço encontrado!");
        const enderecoFmt = `${data.logradouro}, ${data.bairro}, ${data.localidade}/${data.uf}`;
        enderecoEl.value = enderecoFmt;
      }
    } catch (error) {
      setStatus("Resposta inválida do servidor.");
    }
  } else {
    setStatus(`Falha na consulta. Erro: ${xhttp.status}`);
  }
}
```
- `**if (xhttp.readyState === 4)**`: Verifica se a requisição foi concluída.
- `**if (xhttp.status === 200)**`: Verifica se o status HTTP é 200 (OK), indicando sucesso.
- `**try...catch**`: Trata erros que possam ocorrer ao tentar converter a resposta JSON, como uma resposta inválida do servidor.
- `**JSON.parse()**`: Converte a string JSON da resposta em um objeto JavaScript que pode ser facilmente manipulado.
### **5. Conectando com os Eventos do Usuário**
Por fim, a função `buscarCepXhttp` é conectada aos eventos de clique do botão e da tecla "Enter" no campo de CEP.
JavaScript
```jsx
buscarBtn.addEventListener("click", buscarCepXhttp); // Executa a função ao clicar no botão
cepInput.addEventListener("keydown", (e) => {
  if (e.key === "Enter") {
    e.preventDefault(); // Impede o recarregamento da página
    buscarCepXhttp(); // Executa a função ao pressionar Enter
  }
});
```
- `**addEventListener()**`: Anexa um "ouvinte de evento" ao elemento. Quando o evento (`click` ou `keydown`) ocorre, a função é executada.
- `**e.preventDefault()**`: Impede o comportamento padrão do formulário, que seria recarregar a página ao pressionar Enter.
  
### Código completo
```jsx
// 1. Referências dos Elementos
const cepInput = document.getElementById("cep");
const buscarBtn = document.getElementById("btn-buscar-cep");
const statusEl = document.getElementById("msg");
const enderecoEl = document.getElementById("endereco");
// 2. Funções Auxiliares
function setStatus(txt) {
  if (statusEl) {
    statusEl.textContent = txt;
  } else {
    console.log("[STATUS]", txt);
  }
}
function setLoading(isLoading) {
  if (!buscarBtn) return;
  buscarBtn.disabled = isLoading;
  buscarBtn.textContent = isLoading ? "Buscando..." : "Buscar CEP";
}
// 3. A Função Principal AJAX
function buscarCepXhttp() {
  // Preparação
  const cep = cepInput.value;
  const url = `https://viacep.com.br/ws/${cep}/json`;
  setStatus("Consultando...");
  setLoading(true);
  // Criação e Configuração do XMLHttpRequest
  const xhttp = new XMLHttpRequest();
  xhttp.open("GET", url, true);
  xhttp.timeout = 10000; // timeout de 10 segundos
  // Manipulador de Eventos
  xhttp.onreadystatechange = function() {
    // 4. Processando a Resposta
    if (xhttp.readyState === 4) { // Requisição concluída
      setLoading(false);
      if (xhttp.status === 200) { // Sucesso (OK)
        try {
          const data = JSON.parse(xhttp.responseText);
          if (data.erro) {
            setStatus("CEP não encontrado.");
          } else {
            setStatus("Endereço encontrado!");
            const enderecoFmt = `${data.logradouro}, ${data.bairro}, ${data.localidade}-${data.uf}`;
            enderecoEl.value = enderecoFmt;
          }
        } catch (error) {
          setStatus("Resposta inválida do servidor.");
        }
      } else {
        setStatus(`Falha na consulta. Erro: ${xhttp.status}`);
      }
    }
  };
  // Envia a requisição
  xhttp.send();
}
// 5. Conectando com os Eventos do Usuário
buscarBtn.addEventListener("click", buscarCepXhttp);
cepInput.addEventListener("keydown", (e) => {
  if (e.key === "Enter") {
    e.preventDefault();
    buscarCepXhttp();
  }
});
```