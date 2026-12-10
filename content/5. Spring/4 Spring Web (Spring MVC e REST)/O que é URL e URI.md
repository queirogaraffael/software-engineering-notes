Para simplificar, imagine a internet como uma cidade enorme. Para encontrar uma casa, você precisa de um endereço. Tanto a **URL** (Uniform Resource Locator) quanto a **URI** (Uniform Resource Identifier) são tipos de "endereços" usados na internet, mas com finalidades levemente diferentes.
---
### URI: Identificador de Recursos
A **URI** é um termo mais amplo e se refere a qualquer sequência de caracteres que identifica um recurso. Esse recurso pode ser um documento, uma imagem, um e-mail, um arquivo, ou qualquer outra coisa. A URI apenas **identifica** o recurso, não necessariamente informa como acessá-lo.
- **Exemplo:**
	- `urn:isbn:0451450523` - Esse URI identifica o livro "The Last Unicorn" usando seu número de ISBN. Ele diz **o que** é o recurso, mas não **onde** ele está.
	- `mailto:contato@exemplo.com` - Este URI identifica uma caixa de e-mail. Ele diz **o que** é o recurso (uma caixa de e-mail), mas não te dá a localização exata de como chegar lá.
---
### URL: Localizador de Recursos
A **URL** é um tipo de **URI**. A diferença é que a URL, além de identificar um recurso, também fornece o **endereço** de como chegar até ele. Ela contém informações específicas sobre a localização do recurso e o protocolo que deve ser usado para acessá-lo.
- **Exemplo:**
	- `https://www.google.com/search?q=gatos` - Essa URL identifica um recurso (a página de resultados de busca por "gatos") e informa exatamente como chegar até ele: usando o protocolo **HTTPS** no domínio **[www.google.com](https://www.google.com/)** e o caminho **/search?q=gatos**.
	- `ftp://ftp.exemplo.com/arquivos/documento.pdf` - Essa URL identifica um arquivo PDF e informa que ele pode ser acessado no domínio **ftp.exemplo.com** usando o protocolo **FTP**.
---
### Tabela de Comparação
|   |   |   |
|---|---|---|
|Característica|URI (Uniform Resource Identifier)|URL (Uniform Resource Locator)|
|**Função Principal**|**Identifica** um recurso de forma única.|**Localiza** um recurso e informa como acessá-lo.|
|**Abrangência**|Mais ampla. **URLs são subtipos de URIs.**|Mais específica.|
|**Exemplos**|`urn:isbn:0451450523`, `mailto:contato@exemplo.com`|`https://www.google.com`, `ftp://exemplo.com/arquivo.zip`|
---
### Conclusão: a relação entre URL e URI
Todo URL é uma URI, mas nem toda URI é um URL.
- **Pense assim:** Todos os carros são veículos, mas nem todos os veículos são carros (uma bicicleta, por exemplo, é um veículo, mas não um carro). Da mesma forma, toda **URL** é uma **URI**, mas uma URI pode não ser um URL.
Geralmente, no dia a dia, as pessoas usam o termo **URL** para se referir a endereços de sites e recursos na web. E isso está correto, já que praticamente tudo que acessamos hoje é um recurso que tem um local específico. O termo **URI** é mais comum em discussões técnicas, como em especificações de programação e web services, onde a simples identificação de um recurso é o foco principal.