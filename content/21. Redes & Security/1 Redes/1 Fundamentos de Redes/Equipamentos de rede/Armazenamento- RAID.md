RAID, que significa "Conjunto Redundante de Discos Independentes", é um conjunto de técnicas para combinar múltiplas unidades de armazenamento (como HDs ou SSDs) para que funcionem como um único sistema. O objetivo é melhorar o desempenho, a confiabilidade ou uma combinação de ambos.
---
### **Modos Básicos**
Estes são os níveis fundamentais de RAID, cada um com uma abordagem diferente para armazenar dados.
- **RAID 0 (Divisão de Dados):** Os dados são divididos e gravados em todos os discos do conjunto. Isso aumenta significativamente a velocidade de leitura e escrita. A capacidade total é a soma da capacidade de todos os discos.
- **RAID 1 (Espelhamento):** Os dados são duplicados e gravados de forma idêntica em todos os discos do conjunto. Isso oferece alta confiabilidade, pois se um disco falhar, os dados estão seguros no outro. A capacidade total é igual à capacidade de um único disco.
- **RAID 5:** Os dados são divididos entre os discos (como no RAID 0), mas também são gravadas informações de paridade distribuídas entre todas as unidades. A paridade permite que os dados sejam reconstruídos se um dos discos falhar. Não há necessidade de um disco dedicado apenas para paridade.
- **RAID 6:** É uma evolução do RAID 5 que adiciona um segundo bloco de informações de paridade, também distribuído por todos os discos8. Isso aumenta ainda mais a confiabilidade, permitindo que o sistema sobreviva à falha de até dois discos simultaneamente9.
- **Modos Incomuns:** Os níveis RAID 2, 3 e 4 são implementações mais antigas que hoje não são normalmente encontradas na prática. O RAID 2 usava um código de correção de erros (ECC) , enquanto o RAID 3 e 4 usavam um disco dedicado para paridade.
---
### **Modos Combinados (Aninhados)**
Os modos combinados, ou aninhados, criam um arranjo RAID a partir de outros arranjos RAID.
- **RAID 10 (ou RAID 1+0):** Primeiro, são criados múltiplos conjuntos em RAID 1 (espelhamento) e, em seguida, um RAID 0 é montado para dividir os dados entre esses conjuntos espelhados13. Oferece alta performance e alta redundância. A capacidade total é a metade da soma da capacidade de todos os discos14.
- **RAID 01 (ou RAID 0+1):** É o inverso do RAID 10. Primeiro, são criados conjuntos em RAID 0 (divisão) e, em seguida, um RAID 1 é montado para espelhar esses conjuntos.
- **RAID 50 (ou RAID 5+0):** Vários arranjos RAID 5 são combinados com um RAID 0, que divide os dados entre eles16. O resultado é um sistema com o desempenho do RAID 0 e a proteção de paridade do RAID 5.
- **RAID 60 (ou RAID 6+0):** De forma semelhante, múltiplos arranjos RAID 6 são combinados com um RAID 017. Isso oferece um desempenho ainda maior e a proteção de paridade dupla do RAID 6.