# Administração e Infraestrutura de Nuvem com Microsoft Azure

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-identidade-5E5CDE)
![Bicep](https://img.shields.io/badge/IaC-ARM%20%2F%20Bicep-orange)
![Labs](https://img.shields.io/badge/Labs%20oficiais-AZ--104%20%C2%B7%20AZ--500-brightgreen)

> Projeto acadêmico de **administração de nuvem Microsoft Azure**, desenvolvido na graduação em Tecnologia da Informação (ESTI), com execução prática de **laboratórios oficiais Microsoft das trilhas de certificação AZ-104 (Azure Administrator) e AZ-500 (Azure Security Engineer)** — cobrindo identidade, governança, redes, resiliência, monitoramento e resposta a incidentes.

O trabalho completo — com evidências de execução (capturas do Portal, PowerShell e Azure CLI) e análises teóricas fundamentadas na documentação Microsoft Learn — está disponível em PDF neste repositório:

📄 **[Administração e Infraestrutura De Nuvem Com Microsoft Azure.pdf](./Administração e Infraestrutura De Nuvem Com Microsoft Azure.pdf)**

---

## 📑 Índice

- [Sobre o projeto](#-sobre-o-projeto)
- [Competências demonstradas](#-competências-demonstradas)
- [Serviços e ferramentas utilizados](#-serviços-e-ferramentas-utilizados)
- [Destaques técnicos](#-destaques-técnicos)
- [Relação com certificações](#-relação-com-certificações)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Autor](#-autor)

---

## 💡 Sobre o projeto

Avaliação final (AT) da disciplina **Administração e Infraestrutura de Nuvem com Microsoft Azure**, estruturada em **7 entregas por competência**. Cada entrega combina:

1. **Execução prática** de um laboratório oficial Microsoft (ambiente real do Azure);
2. **Evidências registradas** — capturas de tela do Azure Portal, PowerShell e Azure CLI;
3. **Questões teóricas de análise**, respondidas com fundamentação em cenários corporativos e referências da documentação oficial.

O fio condutor é o ciclo completo de administração de nuvem em ambiente corporativo: **quem acessa** (identidade) → **sob quais regras** (governança) → **em qual rede** (conectividade) → **com qual resiliência** (backup/DR) → **com qual visibilidade** (monitoramento) → **com qual resposta** (segurança/SOC).

---

## 🎯 Competências demonstradas

| # | Entrega | Laboratório oficial | O que foi feito |
| - | ------- | ------------------- | ---------------- |
| 1 | **Identidades, conformidade e acesso seguro** | AZ-500 · Lab 01 — Role-Based Access Control | Criação de usuários e grupos no Entra ID por três métodos (Portal, PowerShell, CLI); atribuição de RBAC a grupos via IAM; análise de menor privilégio, delegação e auditoria |
| 2 | **Governança e deploy declarativo (IaC)** | Lab 02b — Azure Policy · AZ-104 · Lab 03 — ARM Templates | Políticas de exigência e herança de tags com remediation tasks; resource locks; export, alteração e redeploy de templates ARM via PowerShell, CLI e **Bicep** |
| 3 | **Conectividade entre redes e controle de rotas** | AZ-104 · Lab 05 — Intersite Connectivity | VNet peering, testes de conectividade e rotas customizadas (UDR); análise de segmentação e roteamento |
| 4 | **Backup e restauração** | Azure Backup · Recovery Services Vault | Análise de políticas de backup, retenção e cenários de restauração corporativa |
| 5 | **Recuperação de desastres** | AZ-104 · Lab 10 — Implement Data Protection | Provisionamento via template, configuração e monitoramento de backup de VM, replicação com **Azure Site Recovery** |
| 6 | **Monitoramento avançado** | AZ-104 · Lab 11 — Implement Monitoring | Alertas operacionais, Action Groups, Alert Processing Rules e consultas **KQL** no Log Analytics |
| 7 | **Detecção e resposta (SOC)** | AZ-500 · Lab 11 — Microsoft Sentinel | Onboarding do Sentinel, conector Azure Activity, regras analíticas, **playbook automatizado com Logic Apps** e validação de resposta a incidente |

---

## 🛠 Serviços e ferramentas utilizados

**Identidade e acesso:** Microsoft Entra ID · RBAC · Acesso Condicional (MFA, named locations, contas break-glass, sign-in/user risk)

**Governança e IaC:** Azure Policy · Tags e Remediation Tasks · Resource Locks · ARM Templates (JSON) · Bicep

**Computação e redes:** Máquinas Virtuais · Availability Sets · Availability Zones · VM Scale Sets · VNet Peering · UDR (rotas customizadas)

**Resiliência:** Azure Backup · Recovery Services Vault · Azure Site Recovery (ASR)

**Observabilidade e segurança:** Azure Monitor · Log Analytics (KQL) · Action Groups · Application Insights · Microsoft Sentinel · Logic Apps (playbooks)

**Interfaces de administração:** Azure Portal · Azure PowerShell · Azure CLI

---

## ⭐ Destaques técnicos

- **Administração multi-interface** — as mesmas operações executadas por Portal, PowerShell e CLI, demonstrando domínio além do "clique no portal";
- **Governança como código** — políticas preventivas (Azure Policy) versus mecanismos reativos (RBAC, Locks), com IaC em ARM/Bicep para padronização, rastreabilidade e controle de deriva em ambientes multiassinatura;
- **Desenho de Acesso Condicional realista** — MFA condicionado a localização confiável, proteção de contas privilegiadas, exclusão de contas break-glass e políticas separadas por risco de sign-in/usuário;
- **Análise comparativa de resiliência** — VM isolada × Availability Set × Availability Zones × VMSS, mapeando cada opção ao tipo de falha mitigada e ao cenário corporativo adequado;
- **Pipeline completo de resposta a incidentes** — do conector de dados no Sentinel à regra analítica, playbook automatizado e incidente validado de ponta a ponta.

---

## 📜 Relação com certificações

Os laboratórios executados integram o material oficial de preparação Microsoft para:

- **AZ-104 — Microsoft Azure Administrator** (Labs 03, 05, 10 e 11)
- **AZ-500 — Microsoft Azure Security Technologies** (Labs 01 e 11)

---

## 🗂 Estrutura do repositório

```
.
├── README.md                        →  este documento
└── JoaoVitorMarinsCorrea.pdf        →  trabalho completo com evidências e análises
```

> 💡 O PDF contém todas as capturas de tela dos laboratórios executados no ambiente Azure, além das respostas teóricas com referências à documentação Microsoft Learn.

---

## ✍ Autor

**João Vítor Marins Corrêa** · [GitHub @marinsJava](https://github.com/marinsJava) · [LinkedIn](https://www.linkedin.com/in/jmarinsti/)

Disciplina: Administração e Infraestrutura de Nuvem com Microsoft Azure · Prof. Fábio Oliveira · ESTI · Dezembro/2025
