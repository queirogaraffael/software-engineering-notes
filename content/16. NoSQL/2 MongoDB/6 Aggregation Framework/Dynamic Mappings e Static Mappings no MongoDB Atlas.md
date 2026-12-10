## Visão geral
No **MongoDB Atlas Search**, antes de executar consultas utilizando o estágio:
```jsx
$search
```
é necessário criar um **Search Index**.
Durante a criação desse índice, é preciso definir como os campos dos documentos serão indexados.
Existem duas estratégias principais:
1. **Dynamic Mapping**
	- O Atlas Search identifica automaticamente os campos.
	- Menos configuração manual.
	- Menor controle sobre o que será pesquisável.
2. **Static Mapping**
	- Os campos são definidos manualmente.
	- Maior controle sobre a estrutura do índice.
	- Mais utilizado em aplicações de produção.
---
# Dynamic Mapping
## Conceito
O **dynamic mapping** permite que o Atlas Search descubra automaticamente os campos presentes nos documentos e crie índices para eles.
Ele é configurado com:
```jsx
{
    mappings: {
        dynamic: true
    }
}
```
Exemplo:
```jsx
db.movies.createSearchIndex(
    {
        mappings: {
            dynamic: true
        }
    }
)
```
Nesse caso, o Atlas Search analisa os documentos da coleção e decide quais campos podem ser indexados.
---
# Exemplo com Dynamic Mapping
Imagine uma coleção:
```json
{
    "_id": 1,
    "title": "The Matrix",
    "plot": "A hacker discovers a simulated reality",
    "year": 1999,
    "genres": [
        "Action",
        "Sci-Fi"
    ]
}
```
Com:
```jsx
dynamic: true
```
o Atlas Search pode criar índices automaticamente para:
```
title
plot
year
genres
```
Não é necessário declarar cada campo individualmente.
---
# Vantagens do Dynamic Mapping
## 1. Menos configuração
Você não precisa conhecer todos os campos previamente.
Exemplo:
Documento inicial:
```json
{
    "name": "Notebook",
    "brand": "Dell"
}
```
Novo documento:
```json
{
    "name": "Mouse",
    "brand": "Logitech",
    "dpi": 16000,
    "wireless": true
}
```
Com:
```jsx
dynamic: true
```
novos campos podem ser adicionados ao índice automaticamente.
---
## 2. Útil para schemas flexíveis
MongoDB permite documentos com estruturas diferentes.
Exemplo:
Produto A:
```json
{
    "name": "Notebook",
    "ram": 16
}
```
Produto B:
```json
{
    "name": "Mouse",
    "dpi": 16000
}
```
O dynamic mapping facilita trabalhar com esses modelos variáveis.
---
# Desvantagens do Dynamic Mapping
Apesar da praticidade, ele pode gerar problemas.
Imagine:
```json
{
    "name": "João",
    "email": "joao@email.com",
    "passwordHash": "abc123",
    "internalCode": "XYZ"
}
```
Com:
```jsx
dynamic: true
```
o Atlas Search pode tentar indexar todos esses campos.
Isso pode causar:
- aumento do tamanho do Search Index;
- maior consumo de recursos;
- indexação de campos desnecessários;
- exposição de campos que não deveriam participar de buscas.
Por isso, aplicações maiores geralmente preferem controlar explicitamente os campos.
---
# Static Mapping
## Conceito
No **static mapping**, o desenvolvedor define exatamente quais campos serão indexados.
A configuração começa com:
```jsx
{
    mappings: {
        dynamic: false
    }
}
```
Exemplo:
```jsx
db.movies.createSearchIndex(
    {
        mappings: {
            dynamic: false
        }
    }
)
```
Agora nenhum campo será indexado automaticamente.
---
# Declarando campos manualmente
Exemplo:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            plot: {
                type: "string"
            }
        }
    }
}
```
Agora somente:
```
plot
```
será pesquisável.
---
## Exemplo
Documento:
```json
{
    "title": "Interstellar",
    "plot": "A group of astronauts travels through space",
    "year": 2014
}
```
Configuração:
```jsx
fields: {
    plot: {
        type: "string"
    }
}
```
Resultado:
Indexado:
```
plot
```
Não indexado:
```
title
year
```
---
# Comparação Dynamic vs Static
|Característica|Dynamic Mapping|Static Mapping|
|---|---|---|
|Configuração|Automática|Manual|
|Controle dos campos|Baixo|Alto|
|Flexibilidade|Alta|Menor|
|Tamanho do índice|Pode aumentar|Controlado|
|Manutenção|Mais simples|Exige configuração|
|Uso comum|Protótipos|Produção|
---
# Combinando Dynamic e Static Mapping
Uma abordagem bastante utilizada é combinar os dois modelos.
Exemplo:
```jsx
db.movies.createSearchIndex(
    "plotReleasedIndex",
    {
        mappings: {
            dynamic: false,
            fields: {
                plot: {
                    type: "string"
                },
                released: {
                    type: "embeddedDocument",
                    dynamic: true
                }
            }
        }
    }
)
```
---
# Entendendo essa configuração
Primeiro:
```jsx
dynamic: false
```
define o comportamento padrão:

> Nenhum campo será indexado automaticamente.
Então:
```json
{
    "title": "Inception",
    "plot": "A thief enters people's dreams",
    "released": {
        "year": 2010,
        "country": "USA"
    }
}
```
---
## Campo `title`
Não será indexado.
Motivo:
Ele não foi declarado em:
```jsx
fields
```
---
## Campo `plot`
Será indexado.
Porque foi declarado:
```jsx
plot: {
    type: "string"
}
```
---
## Campo `released`
Possui:
```jsx
type: "embeddedDocument"
```
Isso indica que é um documento dentro de outro documento.
Além disso:
```jsx
dynamic: true
```
permite descoberta automática dentro desse objeto.
---
Exemplo:
```json
{
    "released": {
        "year": 2010,
        "country": "USA",
        "region": "North America"
    }
}
```
Todos esses campos podem ser indexados:
```
released.year
released.country
released.region
```
---
# Por que usar Dynamic dentro de um campo específico?
Essa estratégia oferece equilíbrio entre controle e flexibilidade.
Exemplo:
Documento:
```json
{
    "title": "Avatar",
    "plot": "A movie about Pandora",
    "metadata": {
        "director": "James Cameron",
        "studio": "Fox",
        "language": "English"
    }
}
```
Configuração:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            plot: {
                type: "string"
            },
            metadata: {
                type: "embeddedDocument",
                dynamic: true
            }
        }
    }
}
```
Resultado:
Indexado:
```
plot
metadata.director
metadata.studio
metadata.language
```
Não indexado:
```
title
```
---
# Estratégia recomendada
Uma arquitetura comum em aplicações reais:
## Nível raiz
Usar:
```jsx
dynamic: false
```
Benefícios:
- evita indexação acidental;
- reduz tamanho do índice;
- melhora controle.
---
## Documentos internos específicos
Usar:
```jsx
dynamic: true
```
quando existe uma parte flexível do documento.
Exemplo:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            name: {
                type: "string"
            },
            description: {
                type: "string"
            },
            attributes: {
                type: "embeddedDocument",
                dynamic: true
            }
        }
    }
}
```
Nesse caso:
Indexado:
```
name
description
attributes.*
```
Não indexado:
```
qualquer outro campo fora desses caminhos
```
---
# Resumo
|Conceito|Função|
|---|---|
|Dynamic Mapping|Descobre campos automaticamente|
|Static Mapping|Define campos manualmente|
|`dynamic: true`|Permite indexação automática|
|`dynamic: false`|Bloqueia indexação automática|
|`fields`|Define campos indexados|
|`embeddedDocument`|Permite mapear documentos internos|
|Dynamic + Static|Combina controle e flexibilidade|
---
# Conceito principal
O **Dynamic Mapping** prioriza flexibilidade, enquanto o **Static Mapping** prioriza controle.
Em aplicações pequenas ou em fase de desenvolvimento, o dynamic mapping pode acelerar a criação do Search Index.
Em aplicações maiores, uma configuração híbrida costuma ser mais adequada:
- campos importantes definidos explicitamente;
- estruturas internas flexíveis usando dynamic mapping apenas onde necessário.