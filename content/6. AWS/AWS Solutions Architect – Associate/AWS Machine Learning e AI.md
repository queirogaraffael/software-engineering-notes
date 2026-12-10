## 1. Amazon Rekognition
O **Amazon Rekognition** é um serviço de Inteligência Artificial usado para **análise de imagens e vídeos**.
Ele permite identificar objetos, pessoas, cenas, atividades e determinados atributos presentes em imagens e vídeos.
### Principais funcionalidades
- Detecção de objetos e cenas.
- Reconhecimento e análise facial.
- Comparação de rostos.
- Detecção de pessoas em vídeos.
- Moderação de conteúdo.
- Detecção de texto em imagens.
- Análise de imagens e vídeos.
### Exemplos
Uma aplicação poderia usar Rekognition para:
- Identificar se uma imagem contém um carro.
- Detectar rostos em uma fotografia.
- Comparar uma selfie com uma foto previamente cadastrada.
- Detectar conteúdo inadequado em imagens.
### Resumo

> **Rekognition = análise de imagens e vídeos.**
---
# 2. Amazon Transcribe
O **Amazon Transcribe** converte **fala em texto** utilizando Machine Learning.
É conhecido como **Speech-to-Text**.
### Exemplo
Você possui um arquivo:
```
audio.mp3
```
O Transcribe pode transformá-lo em:
```
"Hello, welcome to our application."
```
### Principais funcionalidades
- Conversão de áudio para texto.
- Transcrição de chamadas.
- Identificação de diferentes participantes.
- Suporte a múltiplos idiomas.
- Geração de legendas.
- Processamento de áudio em aplicações.
### Exemplo de uso
Uma central de atendimento pode gravar as ligações e utilizar o Transcribe para transformar as conversas em texto, permitindo posteriormente realizar análise do conteúdo.
### Resumo

> **Transcribe = Speech-to-Text.**
---
# 3. Amazon Polly
O **Amazon Polly** faz o processo inverso do Transcribe.
Ele transforma **texto em voz**.
É conhecido como **Text-to-Speech (TTS)**.
### Exemplo
Entrada:
```
"Welcome to Amazon Web Services."
```
Saída:
```
Áudio contendo a frase.
```
### Aplicações
Pode ser utilizado para:
- Assistentes virtuais.
- Aplicações que precisam ler textos.
- Sistemas de acessibilidade.
- Aplicações educacionais.
- Sistemas de atendimento automatizado.
### Resumo

> **Polly = Text-to-Speech.**
Uma forma simples de memorizar:
```
Transcribe
Áudio → Texto
Polly
Texto → Áudio
```
---
# 4. Amazon Translate
O **Amazon Translate** é um serviço de tradução automática baseado em Machine Learning.
Ele permite traduzir textos entre diferentes idiomas.
### Exemplo
```
English:
"Hello, how are you?"
↓
Português:
"Olá, como você está?"
```
### Aplicações
Pode ser utilizado em:
- Aplicações multilíngues.
- Sites internacionais.
- Sistemas de atendimento.
- Tradução automática de documentos e mensagens.
- Comunicação entre usuários de diferentes idiomas.
### Resumo

> **Translate = tradução automática de texto.**
---
# 5. Amazon Lex
O **Amazon Lex** é utilizado para criar **chatbots e interfaces conversacionais**.
Ele utiliza tecnologias semelhantes às utilizadas em assistentes virtuais para entender a linguagem natural.
O Lex trabalha principalmente com:
- **Natural Language Understanding (NLU)**.
- **Speech Recognition**.
- Intenções.
- Slots.
- Conversas.
### Exemplo
Um usuário diz:
```
"Quero reservar um quarto para amanhã."
```
O Lex pode interpretar:
```
Intent: ReservarQuarto
Data: amanhã
```
A aplicação pode então executar a lógica necessária.
### Resumo

> **Lex = criação de chatbots e interfaces conversacionais.**
---
# 6. Amazon Connect
O **Amazon Connect** é um serviço de **Contact Center na nuvem**.
Ele permite criar centrais de atendimento sem precisar administrar toda a infraestrutura tradicional de telefonia.
Pode trabalhar junto com outros serviços AWS.
Por exemplo:
```
Cliente
   ↓
Amazon Connect
   ↓
Amazon Lex
   ↓
Entendimento da solicitação
   ↓
Lambda
   ↓
Sistema da empresa
```
### Exemplo
Um cliente liga para uma empresa e diz:

> "Quero saber o status do meu pedido."
O Amazon Connect pode receber a chamada, enquanto o Lex interpreta a solicitação e uma Lambda consulta o sistema da empresa.
### Resumo

> **Connect = Contact Center na AWS.**
### Lex + Connect
Uma combinação importante para memorizar:

> **Lex = conversa/chatbot**
> 
> **Connect = central de atendimento/contact center**
---
# 7. Amazon Comprehend
O **Amazon Comprehend** é um serviço de **Natural Language Processing (NLP)**.
Ele utiliza Machine Learning para analisar textos e encontrar informações relevantes.
### Pode identificar
- Sentimentos.
- Entidades.
- Frases-chave.
- Idioma.
- Sintaxe.
- Informações relevantes no texto.
### Análise de sentimento
Por exemplo:
```
"Esse produto é excelente!"
```
O Comprehend pode identificar sentimento:
```
Positive
```
Outro exemplo:
```
"O atendimento foi horrível."
```
Resultado:
```
Negative
```
### Exemplo de aplicação
Uma empresa recebe milhares de avaliações de clientes.
Em vez de analisar manualmente cada comentário, pode utilizar o Comprehend para classificar automaticamente os sentimentos.
### Resumo

> **Comprehend = análise de linguagem natural e textos.**
---
# 8. Amazon Comprehend Medical
O **Amazon Comprehend Medical** é uma versão especializada do Comprehend para **textos médicos**.
Ele utiliza Machine Learning para identificar informações relevantes em documentos e textos clínicos.
Pode identificar, por exemplo:
- Condições médicas.
- Medicamentos.
- Dosagens.
- Sintomas.
- Procedimentos.
- Informações relacionadas à saúde.
### Exemplo
Um documento médico pode conter:
```
Patient was prescribed 500mg of medication X.
```
O serviço pode identificar informações como:
```
Medication: X
Dosage: 500mg
```
### Resumo

> **Comprehend Medical = NLP especializado em informações médicas.**
---
# 9. Amazon SageMaker AI
O **Amazon SageMaker AI** é uma plataforma da AWS para **construir, treinar, implantar e gerenciar modelos de Machine Learning**.
Ele é muito mais abrangente que serviços como Rekognition ou Transcribe.
Enquanto esses serviços oferecem modelos de AI prontos para tarefas específicas, o SageMaker permite trabalhar com **modelos próprios e customizados**.
### Fluxo básico
```
Dados
  ↓
Preparação
  ↓
Treinamento
  ↓
Modelo ML
  ↓
Deploy
  ↓
Predições
```
### Principais usos
- Preparação de dados.
- Treinamento de modelos.
- Avaliação de modelos.
- Deploy de modelos.
- Inferência.
- Monitoramento.
- MLOps.
### Exemplo
Imagine uma empresa que deseja prever se uma transação bancária é fraudulenta.
Ela poderia:
```
Histórico de transações
        ↓
Treinar modelo
        ↓
SageMaker AI
        ↓
Modelo de detecção de fraude
        ↓
Nova transação
        ↓
Predição: fraude / não fraude
```
### Resumo

> **SageMaker AI = plataforma para construir, treinar e disponibilizar modelos de Machine Learning.**
---
# 10. Amazon Kendra
O **Amazon Kendra** é um serviço de **busca inteligente baseado em Machine Learning**.
Ele pode pesquisar informações dentro de diferentes fontes de dados e compreender melhor a intenção do usuário.
É especialmente útil para **Enterprise Search**.
### Exemplo
Uma empresa possui:
- Documentação.
- PDFs.
- Wikis.
- Manuais.
- FAQs.
- Documentos internos.
Um funcionário pesquisa:
```
"Qual é a política para trabalhar remotamente?"
```
O Kendra pode procurar nos documentos disponíveis e retornar informações relevantes.
### Característica importante
O Kendra é mais inteligente que uma simples busca baseada em palavras-chave porque pode utilizar **entendimento semântico** para encontrar informações relacionadas à pergunta.
### Resumo

> **Kendra = busca inteligente/Enterprise Search.**
---
# 11. Amazon Personalize
O **Amazon Personalize** permite criar **sistemas de recomendação personalizados**.
Ele utiliza Machine Learning para analisar o comportamento dos usuários e recomendar itens relevantes.
### Exemplo
Imagine um e-commerce.
O usuário visualizou:
```
Notebook
Mouse
Teclado
```
O Personalize pode utilizar essas informações para recomendar:
```
Monitor
Headset
Suporte para notebook
```
### Pode utilizar dados como
- Histórico de compras.
- Produtos visualizados.
- Cliques.
- Avaliações.
- Preferências.
- Interações do usuário.
### Aplicações
- E-commerce.
- Streaming.
- Recomendação de produtos.
- Recomendação de conteúdo.
- Personalização de experiências.
### Resumo

> **Personalize = recomendações personalizadas com Machine Learning.**
---
# 12. Amazon Textract
O **Amazon Textract** extrai **texto e dados de documentos**.
Ele utiliza Machine Learning para analisar documentos digitalizados, imagens e PDFs.
Uma característica importante é que o Textract consegue trabalhar não apenas com texto simples, mas também com estruturas de documentos.
### Pode extrair
- Texto.
- Formulários.
- Campos.
- Tabelas.
- Dados estruturados.
### Exemplo
Imagine um formulário:
```
Nome: João
CPF: 123.456.789-00
Data: 01/01/2026
```
O Textract pode identificar os campos e seus respectivos valores.
Também pode extrair dados de tabelas.
### OCR
O Textract utiliza tecnologia relacionada a **OCR (Optical Character Recognition)** para reconhecer texto em documentos.
### Resumo

> **Textract = extração de texto e dados estruturados de documentos.**
---
# 13. Machine Learning na AWS — Visão Geral
A AWS possui diversos serviços de Machine Learning especializados.
Uma forma muito boa de estudar para a prova é separar os serviços por finalidade.
|Serviço|Função principal|
|---|---|
|**Rekognition**|Análise de imagens e vídeos|
|**Transcribe**|Áudio → Texto|
|**Polly**|Texto → Áudio|
|**Translate**|Tradução de textos|
|**Lex**|Chatbots e interfaces conversacionais|
|**Connect**|Contact Center|
|**Comprehend**|Análise de textos/NLP|
|**Comprehend Medical**|Análise de textos médicos|
|**SageMaker AI**|Criar, treinar e implantar modelos ML|
|**Kendra**|Busca inteligente/Enterprise Search|
|**Personalize**|Recomendações personalizadas|
|**Textract**|Extração de texto, tabelas e formulários|
---
# 14. Como memorizar para a prova
Uma associação simples:
```
Imagem/Vídeo
    ↓
Rekognition
Áudio → Texto
    ↓
Transcribe
Texto → Áudio
    ↓
Polly
Idioma → Outro idioma
    ↓
Translate
Chatbot
    ↓
Lex
Central de atendimento
    ↓
Connect
Análise de texto
    ↓
Comprehend
Texto médico
    ↓
Comprehend Medical
Criar/Treinar modelos ML
    ↓
SageMaker AI
Busca inteligente
    ↓
Kendra
Recomendação
    ↓
Personalize
Documento → Texto/Dados
    ↓
Textract
```
## Ponto mais importante para a SAA
Para questões de prova, tente identificar **o problema antes de pensar no serviço**.
Por exemplo:
- "Preciso identificar rostos em uma imagem" → **Rekognition**
- "Preciso converter uma gravação de voz em texto" → **Transcribe**
- "Preciso transformar texto em fala" → **Polly**
- "Preciso traduzir textos" → **Translate**
- "Preciso criar um chatbot" → **Lex**
- "Preciso criar uma central de atendimento" → **Connect**
- "Preciso analisar sentimento em comentários" → **Comprehend**
- "Preciso analisar informações de prontuários médicos" → **Comprehend Medical**
- "Preciso construir e treinar meu próprio modelo ML" → **SageMaker AI**
- "Preciso criar uma busca inteligente para documentos corporativos" → **Kendra**
- "Preciso recomendar produtos para usuários" → **Personalize**
- "Preciso extrair texto/tabelas/formulários de PDFs ou documentos" → **Textract**