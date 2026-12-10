Exemplo de job com script multi-linha usando um loop `while` em shell. O operador `|` no YAML preserva quebras de linha, permitindo escrever blocos de shell script diretamente no campo `script`.
```yaml
job11.1:
  script:
    - echo "Script com mais de uma linha."
    - |
      i=0
      while [ $i -ne 5 ]
        do
          i=$(($i+1))
          echo "$i"
      done
```
O loop incrementa `i` de 0 até 5, imprimindo cada valor. O `|` é essencial aqui — sem ele, cada linha seria tratada como um comando separado e a estrutura do `while` seria inválida.