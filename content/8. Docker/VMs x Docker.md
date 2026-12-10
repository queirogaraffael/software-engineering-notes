![[1. Engenharia de Software/attachments/66278b6d-acbd-4246-9bba-59fdeee37c32/Attachments/VM.png]]
![[1. Engenharia de Software/attachments/72c2869d-7c40-479f-a775-28622faa96d9/Attachments/Docker.png]]
## Visão geral (intuição rápida)
- **VMs** virtualizam **hardware** → cada aplicação roda dentro de um _sistema operacional completo_.
- **Containers** virtualizam o **sistema operacional** → aplicações compartilham o mesmo kernel.

> Pense assim: VM = computador dentro do computador.
> 
> **Container = processo isolado melhorado**.
---
## 1 - Hypervisor (VMs)
### O que ele faz
Virtualiza **hardware**.
### Onde atua
Entre o **hardware físico** e os **sistemas operacionais**.
### O que ele cria
**→ Máquinas Virtuais (VMs)**
Cada VM possui:
- seu **próprio kernel**
- seu **próprio sistema operacional**
- CPU, memória, disco e rede **virtualizados**
### Exemplos de hypervisors
- VMware
- VirtualBox
- KVM
- Hyper-V
- Xen
### Arquitetura (modelo mental)
```
Infraestrutura física
└── Sistema Operacional do Host
    └── Hypervisor
        ├── VM 1 (Linux + kernel próprio + app)
        ├── VM 2 (Windows + kernel próprio + app)
        └── VM 3 (Linux + kernel próprio + app)
```
### Características
- Isolamento **muito forte**
- Alto consumo de recursos
- Boot mais lento (segundos ou minutos)
- Permite rodar **sistemas operacionais diferentes** no mesmo host

> Nos diagramas de VMs, repare que cada aplicação carrega um Guest OS inteiro.
---
## 2 - Docker Daemon (Containers)
### O que ele faz
Virtualiza **o sistema operacional**, não o hardware.
### Onde atua
Em cima do **kernel do sistema operacional do host**.
### O que ele cria
**→ Containers**
Cada container:
- compartilha o **kernel do host**
- possui filesystem, rede e processos isolados
- **não possui um SO completo**
### Exemplos de runtimes
- Docker
- containerd
- Podman
- CRI-O
### Arquitetura (modelo mental)
```
Infraestrutura física
└── Sistema Operacional (kernel Linux)
    └── Docker Daemon
        ├── Container A (app + libs)
        ├── Container B (app + libs)
        └── Container C (app + libs)
```
### Características
- Muito leve
- Inicialização em **milissegundos**
- Isolamento menor que VMs
- Todos dependem do **mesmo kernel**

> Nos diagramas de containers, note que não existe Guest OS por aplicação.
---
## 3 - Diferença essencial (em uma frase)

> Hypervisor virtualiza hardware.
> 
> **Docker virtualiza o sistema operacional (kernel).**
---
## 4 - Comparação direta
|Aspecto|VMs (Hypervisor)|Containers (Docker)|
|---|---|---|
|Nível de virtualização|Hardware|Sistema Operacional|
|Kernel|Um por VM|Compartilhado|
|Peso|Alto|Baixo|
|Tempo de boot|Lento|Quase instantâneo|
|Isolamento|Muito forte|Forte, mas menor|
|SOs diferentes|Sim|Não (mesmo kernel)|
---
## 5 - Onde surge a confusão
Na prática, **containers quase sempre rodam dentro de VMs**, especialmente na cloud:
```
Infraestrutura
└── Hypervisor (AWS / Azure / GCP)
    └── VM Linux
        └── Docker Daemon
            ├── Containers
```
Isso é comum em:
- AWS EC2
- Azure Virtual Machines
- Google Compute Engine
- Kubernetes gerenciado (EKS, AKS, GKE)
### Regra prática
- **Cloud** → usa **hypervisor**
- **Aplicações** → usam **containers**
---
## 6 - Regra mental pra nunca esquecer
- Precisa de **isolamento máximo** ou **SO diferente**? → **VM / Hypervisor**
- Precisa de **agilidade, escala e deploy rápido**? → **Docker / Containers**
---
## Observação final
Containers **não substituem totalmente** VMs, eles **se complementam**.
Na prática moderna: **VMs fornecem isolamento e infraestrutura**, enquanto **containers entregam velocidade e portabilidade**.