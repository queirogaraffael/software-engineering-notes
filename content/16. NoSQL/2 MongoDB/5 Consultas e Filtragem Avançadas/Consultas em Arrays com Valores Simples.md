## Visão geral
No MongoDB, a forma como uma consulta é escrita sobre um campo do tipo **array** altera completamente o comportamento da busca.
Existem duas situações diferentes:
1. Procurar se um array **contém determinado valor**.
2. Verificar se o array completo é **exatamente igual** a outro array.
A diferença principal está no uso ou não dos colchetes (`[]`).
---
# Caso 1: Verificar se um array contém um valor
Documento:
```jsx
{
   _id: 1,
   products: [
      "InvestmentStock",
      "CurrencyService",
      "Brokerage"
   ]
}
```
Consulta:
```jsx
db.accounts.find({
   products: "CurrencyService"
})
```
Também pode ser escrita explicitamente:
```jsx
db.accounts.find({
   products: {
      $eq: "CurrencyService"
   }
})
```
---
## Como o MongoDB interpreta
Quando um campo é um array e a consulta utiliza um valor simples, o MongoDB verifica se **algum elemento do array corresponde ao valor informado**.
A consulta:
```jsx
{
   products: "CurrencyService"
}
```
é interpretada como:
```
Existe algum elemento dentro de products
igual a "CurrencyService"?
```
Como existe:
```jsx
[
   "InvestmentStock",
   "CurrencyService",
   "Brokerage"
]
```
o documento é retornado.
---
# Caso 2: Verificar se o array é exatamente igual
Consulta:
```jsx
db.accounts.find({
   products: [
      "InvestmentStock"
   ]
})
```
Neste caso, o MongoDB não está procurando um elemento dentro do array.
Ele está comparando o array inteiro.
O documento precisa possuir exatamente:
```jsx
{
   products: [
      "InvestmentStock"
   ]
}
```
---
# Comparação de arrays
Para que um array seja considerado igual, o MongoDB verifica:
- Quantidade de elementos.
- Ordem dos elementos.
- Valores dos elementos.
---
## Retorna
Documento:
```jsx
{
   products: [
      "InvestmentStock"
   ]
}
```
Motivo:
```
Array exatamente igual
```
---
## Não retorna
Documento:
```jsx
{
   products: [
      "InvestmentStock",
      "CurrencyService"
   ]
}
```
Motivo:
```
Possui elementos adicionais
```
---
## Não retorna
Documento:
```jsx
{
   products: [
      "CurrencyService",
      "InvestmentStock"
   ]
}
```
Motivo:
```
A ordem dos elementos é diferente
```
---
# Comparação prática
## Procurar elemento dentro do array
```jsx
db.accounts.find({
   products: "CurrencyService"
})
```
Interpretação:
```
products contém "CurrencyService"
```
Exemplos que retornam:
```jsx
{
   products: [
      "CurrencyService"
   ]
}
```
```jsx
{
   products: [
      "InvestmentStock",
      "CurrencyService"
   ]
}
```
---
## Procurar array completo
```jsx
db.accounts.find({
   products: [
      "CurrencyService"
   ]
})
```
Interpretação:
```
products é exatamente ["CurrencyService"]
```
Retorna:
```jsx
{
   products: [
      "CurrencyService"
   ]
}
```
Não retorna:
```jsx
{
   products: [
      "CurrencyService",
      "InvestmentStock"
   ]
}
```
---
# Relação com outros operadores de array
Quando a intenção é procurar múltiplos valores dentro de um array, normalmente são utilizados operadores específicos.
## `$all`
Verifica se o array contém todos os valores informados.
Exemplo:
```jsx
db.accounts.find({
   products: {
      $all: [
         "InvestmentStock",
         "CurrencyService"
      ]
   }
})
```
Retorna documentos onde o array possui os dois valores, independentemente da ordem.
---
## `$in`
Verifica se o array possui pelo menos um dos valores informados.
Exemplo:
```jsx
db.accounts.find({
   products: {
      $in: [
         "InvestmentStock",
         "CurrencyService"
      ]
   }
})
```
Retorna documentos onde existe pelo menos uma correspondência.
---
# Resumo
|Objetivo|Consulta|
|---|---|
|Verificar se o array contém um valor|`{ products: "CurrencyService" }`|
|Verificar se o array é exatamente igual|`{ products: ["InvestmentStock"] }`|
|Verificar se possui todos os valores|`{ products: { $all: [...] } }`|
|Verificar se possui algum dos valores|`{ products: { $in: [...] } }`|
---
# Regra prática
Ao consultar arrays no MongoDB:
```
Valor simples
     ↓
Procura dentro do array
Array com []
     ↓
Compara o array inteiro
```
Portanto:
```jsx
{
   products: "CurrencyService"
}
```
significa:

> "Existe esse valor dentro do array?"
Enquanto:
```jsx
{
   products: ["CurrencyService"]
}
```
significa:

> "O array completo é exatamente esse?"