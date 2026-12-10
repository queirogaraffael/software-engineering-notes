Backups e snapshots são duas técnicas comuns para proteger dados e garantir a recuperação em caso de falhas, exclusões acidentais ou desastres. Embora ambos tenham o objetivo de preservar dados, eles funcionam de maneiras diferentes e são usados em cenários distintos. Abaixo está uma  
explicação detalhada sobre as diferenças entre **backup** e **snapshot**:
---
## **Backup**
### O que é?
Um **backup** é uma cópia completa ou incremental dos dados de um sistema, armazenada em um local seguro (geralmente externo ao sistema original). Ele pode incluir dados, configurações, metadados e até o estado do sistema.
### Características:
1. **Armazenamento Externo**: Os backups são geralmente armazenados em um local separado do sistema original, como um servidor remoto, nuvem ou dispositivo de armazenamento externo.
2. **Cópia Completa ou Incremental**:
	- **Backup Completo**: Copia todos os dados selecionados.
	- **Backup Incremental**: Copia apenas os dados que foram alterados desde o último backup.
3. **Recuperação**: ==Permite restaurar dados para um ponto específico no tempo.==
4. **Frequência**: Pode ser agendado regularmente (diariamente, semanalmente, etc.).
5. **Uso de Espaço**: Backups incrementais economizam espaço, mas a recuperação pode ser mais lenta, pois requer a reconstrução dos dados a partir de múltiplos backups.
### Quando usar?
- Para proteção de longo prazo.
- Para cumprir políticas de retenção de dados (ex.: backups diários por 30 dias).
- ==Para recuperação de desastres (DR).==
### Exemplo:
- Backup de um banco de dados usando o **AWS Backup**.
- Backup de arquivos para um servidor remoto ou nuvem.
---
## **Snapshot**
### O que é?
Um **snapshot** ==é uma captura pontual do estado de um sistema, volume ou disco em um momento específico.== Ele cria uma imagem "congelada" dos dados no exato instante em que é tirado.
### Características:
1. **Armazenamento Local ou na Nuvem**: Snapshots são geralmente armazenados no mesmo ambiente onde o sistema original está em execução (ex.: no mesmo provedor de nuvem).
2. **Cópia Pontual**: Captura o estado dos dados em um único momento.
3. **Recuperação Rápida**: ==Permite restaurar o sistema ou volume rapidamente para o estado no momento do snapshot.==
4. **Uso de Espaço Eficiente**: Muitos sistemas de snapshot usam técnicas como **copy-on-write**, onde apenas as alterações após o snapshot são armazenadas, economizando espaço.
5. **Duração Curta**: Geralmente usado para retenção de curto prazo.
### Quando usar?
- ==Para criar pontos de restauração antes de atualizações ou mudanças críticas.==
- Para recuperação rápida em caso de falhas.
- Para clonagem de volumes ou sistemas.
### Exemplo:
- ==Snapshots de volumes do **Amazon EBS (Elastic Block Store)** na AWS.==
- Snapshots de máquinas virtuais no **VMware** ou **Hyper-V**.
---
## **Diferenças Principais**
|   |   |   |
|---|---|---|
|Característica|Backup|Snapshot|
|**Armazenamento**|Geralmente externo ao sistema original.|Geralmente no mesmo ambiente do sistema.|
|**Tipo de Cópia**|Completa ou incremental.|Pontual (estado no momento da captura).|
|**Velocidade de Recuperação**|Pode ser mais lenta.|Geralmente mais rápida.|
|**Uso de Espaço**|Pode consumir mais espaço.|Mais eficiente em termos de espaço.|
|==**Duração**==|==Longo prazo (semanas, meses, anos).==|==Curto prazo (horas, dias).==|
|**Custo**|Pode ser mais caro devido ao armazenamento externo.|Geralmente mais barato, pois usa o mesmo ambiente.|
---
## **Quando Usar Cada Um?**
- **Backup**:
	- Para proteção de longo prazo.
	- Para cumprir políticas de retenção de dados.
	- ==Para recuperação de desastres (DR).==
- **Snapshot**:
	- Para recuperação rápida após falhas.
	- ==Para criar pontos de restauração antes de mudanças críticas.==
	- Para clonagem de volumes ou sistemas.
---
## **Exemplo na AWS**
- **Backup**:
	- Usar o **AWS Backup** para criar backups regulares de bancos de dados RDS, volumes EBS ou sistemas de arquivos EFS.
	- Armazenar backups em um **Amazon S3** com políticas de retenção.
- **Snapshot**:
	- Criar snapshots de volumes **Amazon EBS** para restaurar rapidamente instâncias EC2.
	- Usar snapshots para clonar volumes ou criar novas instâncias.
---
Em resumo, **backups** são ideais para proteção de longo prazo e recuperação de desastres, enquanto **snapshots** são mais adequados para recuperação rápida e retenção de curto prazo. Ambos são complementares e podem ser usados juntos para garantir a máxima proteção dos dados.