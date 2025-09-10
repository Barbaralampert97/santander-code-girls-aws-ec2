# Santander Code Girls 2025 — Guia Completo AWS / EC2 (Resumo ampliado)

> Material de estudo e documentação do **Desafio 1 — EC2** do bootcamp Santander Code Girls 2025 (DIO).  
> Este README combina suas anotações das aulas com referências atualizadas da documentação AWS (2025).

---

## Índice
- ☁️ O que é Cloud Computing (visão completa)  
- 🌐 Modelos de Serviço: SaaS / PaaS / IaaS (resumo + exemplos)  
- 🌍 Regiões, Availability Zones e Edge Locations  
- 👤 IAM — usuário root, usuários IAM, boas práticas e tags  
- 🔑 Key Pairs (pem / ppk) e como conectar (SSH / RDP / PuTTY)  
- 🖥️ Como acessar a AWS: Console / CLI / CloudShell  
- ⚡ Amazon EC2 — conceitos, tipos, convenções de nomes e parâmetros  
- 💸 Modelos de compra: On-Demand / Reserved / Spot / Savings Plans  
- 🛡️ Segurança de rede: Security Groups vs NACLs / portas importantes  
- 💾 Armazenamento: EBS, Snapshots, AMIs, S3 e Lifecycle  
- 📌 Comandos práticos (exemplos CLI)  
- 🧭 Dicas de operação e otimização de custos  
- 🖼️ Diagramas (Mermaid)  
- 🔗 Referências oficiais (links)

---

## ☁️ O que é Cloud Computing?
**Definição:** entrega de recursos (computação, armazenamento, rede, serviços) pela Internet com pagamento conforme consumo (pay-as-you-go — OPEX).  
**Benefícios:** escalabilidade, elasticidade (auto-scaling), agilidade e redução de CAPEX.  
🔗 (ver AWS: *What is Cloud Computing*). :contentReference[oaicite:0]{index=0}

---

## 🌐 Modelos de Serviço (SaaS / PaaS / IaaS)
**SaaS** — software pronto; você só usa. (Gmail, Spotify, Netflix)  
**PaaS** — plataforma para desenvolver/rodar apps sem gerenciar infra (Heroku, App Engine).  
**IaaS** — infra como serviço: máquinas virtuais, redes e storage (EC2). Você gerencia SO, apps e segurança.

**Resumo prático:** a diferença chave é **quem gerencia cada camada**: infraestrutura, sistema operacional e aplicação.

---

## 🌍 Regiões, Availability Zones (AZs) e Edge Locations
- **Região:** conjunto geográfico com datacenters (ex.: us-east-1).  
- **AZ:** datacenters isolados dentro de uma região (alta disponibilidade).  
- **Edge Locations:** pontos para CDN (CloudFront).  

**Como escolher região/AZ:** latência (proximidade do usuário), conformidade legal, disponibilidade do serviço naquela região e estratégia de redundância (usar múltiplas AZs). :contentReference[oaicite:1]{index=1}

---

## 👤 IAM (Identity and Access Management) — práticas essenciais
- **Usuário root:** criado com o e-mail da conta. **Usar somente para tarefas críticas e poucas vezes**.  
- **Criar usuários IAM** com permissões mínimas (principle of least privilege).  
- **Grupos IAM:** atribua permissões a grupos, não a cada usuário.  
- **Use MFA** (autenticador) para contas com permissões sensíveis.  
- **Tags**: chave/valor para organizar usuários e recursos (ex.: `Projeto=EstudoAWS`).  
- **Chaves de acesso (Access Key ID + Secret Access Key):** só crie quando necessário (CLI/SDK). A `Secret Access Key` aparece **uma única vez** — salve com segurança. :contentReference[oaicite:2]{index=2}

---

## 🔑 Key Pairs (acesso às instâncias)
- **O que é:** par criptográfico (chave pública salva na AWS + chave privada que você baixa `.pem`). Para Windows, a `.pem` é usada para descriptografar a senha administrador e conectar via RDP. :contentReference[oaicite:3]{index=3}
- **Windows + PuTTY:** PuTTY não aceita `.pem`; converta para `.ppk` com o PuTTYgen. :contentReference[oaicite:4]{index=4}
- **Perigo:** a AWS **não** guarda sua chave privada — se perder, você perde acesso (ou precisa usar métodos alternativos: trocar a chave via console/SSM).

**Exemplo (connect Linux):**
```bash
ssh -i minha-chave.pem ec2-user@<ENDERECO_IP_PUBLICO>

🖥️ Formas de acessar a AWS

AWS Management Console (web).

AWS CLI (terminal) — ótimo para scripts e automação.

AWS CloudShell — shell já autenticado no browser, sem instalação local. 
Documentação AWS
+1

⚡ Amazon EC2 — o que é e responsabilidades

EC2 = Elastic Compute Cloud: VMs (instâncias) na nuvem para rodar aplicativos. A AWS fornece o hardware; você administra o sistema operacional, apps, dados e segurança. 
Documentação AWS

Terminologia e convenções de nomes (como interpretar c7i.4xlarge, m6g.large etc.)

Primeira parte (letra) → família (ex.: t, m, c, r) — indica foco (uso geral, memória, computação).

Número após a letra → geração (ex.: 5, 6, 7). Gerações mais novas geralmente trazem CPU/IO melhores.

Sufixos / letras extras → processador/família (ex.: g = Graviton/Arm, i ou n = features de I/O ou rede).

Depois do ponto → tamanho (small, large, 2xlarge, metal).
Para detalhes formais: Instance type naming conventions. 
Documentação AWS
+1

💸 Como escolher o modelo de compra (custos / disponibilidade)
Modelos principais

On-Demand: paga por segundo/minuto conforme uso; sem compromisso.

Reserved Instances (RIs): compromisso 1–3 anos por instância/região → desconto (mas menos flexível).

Savings Plans: alternativa mais flexível que RIs (compromisso em $/hora por 1–3 anos) — recomendado para muitos casos. 
Documentação AWS
+1

Spot Instances: usa capacidade ociosa (spare capacity) da AWS com descontos de até ~90% — pode ser interrompida (terminate/stop/hibernate) quando a AWS precisa da capacidade. Aviso de interrupção 2 minutos antes. Use para workloads tolerantes a interrupção (batch, ML, CI). 
Documentação AWS
+1

Observações práticas

Spot: barato, mas imprevisível — planeje checkpointing / reexecução / fallback. 
Documentação AWS

RIs vs Savings Plans: Savings Plans costumam oferecer flexibilidade maior (aplicam desconto a diferentes famílias/az) e são recomendados; RIs podem garantir capacidade (zonal RIs) em cenários críticos. 
Documentação AWS
+1

🛡️ Segurança de Rede (Security Groups, Network ACLs, portas)

Security Group: firewall stateful ao nível da interface/instância (permissões allow inbound/outbound). Recomendado usar regras específicas (ex.: SSH somente do seu IP). 
Documentação AWS

Network ACL (NACL): firewall stateless ao nível da subnet (tem regras de allow/deny e ordem numérica). Útil como camada extra. 
Documentação AWS

Portas comuns:

22 → SSH (Linux)

3389 → RDP (Windows)

💾 EBS, Snapshots e AMIs (detalhes importantes)
Amazon EBS (Elastic Block Store)

Volumes em bloco anexados a instâncias (persistentes). Cobrança por GB-mês para o volume. 
Documentação AWS

Snapshots de EBS

Snapshots são incrementais: após o primeiro snapshot completo, o próximo salva somente blocos alterados → economia de espaço e tempo. Snapshots são armazenados na infraestrutura da AWS (nível S3 interno). Existe também Snapshot Archive (camada mais barata para retenção longa). 
Documentação AWS
+1

Use-cases dos snapshots:

Backups point-in-time, restauração, criar AMIs, replicar volumes entre regiões/contas.

AMI (Amazon Machine Image)

AMI = template de instância (SO, pacotes, configurações). Ao criar uma AMI, você pode usar um snapshot do root volume; AMIs são específicas por região.

Você pode criar AMI de uma instância em execução (há opção NoReboot para evitar reinício) — cuidado com consistência de dados; criar AMI com instância parada é mais seguro para dados críticos. 
Documentação AWS
+1

🧾 Stop vs Terminate (o que muda na fatura e nos dados)

Stop (EBS-backed): a instância é desligada; você não paga pelo uso de CPU, mas continua pagando pelos volumes EBS anexados, Elastic IPs alocados etc. Ao reiniciar, a instância normalmente é movida para outro host e recebe novo IP público (salvo Elastic IP). 
Documentação AWS
+1

Terminate: instancia é removida; cobrança de compute pára. Se o volume EBS root tiver DeleteOnTermination=true (padrão para root), ele será excluído — verifique se precisa de backup/snapshot antes. 
Documentação AWS
+1

🧠 Otimização de custos (práticas)

Faça inventário: identifique recursos ociosos (instâncias, volumes, EIP não usados).

Use Auto Scaling e desligue ambientes de dev/test fora do expediente (economia grande).

Combine estratégias: On-Demand para picos, Savings Plans/RIs para baseline, Spot para workloads fault-tolerant.

Use AWS Pricing Calculator para estimativas (publica vs in-console; in-console pode importar histórico via Cost Explorer). 
Documentação AWS
+1

📦 S3 — classes de armazenamento e Lifecycle

S3 Standard (frequente) → alta disponibilidade e latência baixa.

Standard-IA, One Zone-IA (infrequent access).

Glacier Instant/Flexible/Deep Archive (arquivamento; recuperação mais lenta e custo menor).

Durabilidade: S3 foi projetado para 11 nines (99.999999999%) de durabilidade. Use Lifecycle rules para mover objetos entre classes automaticamente. 
Documentação AWS
+1

1) SaaS / PaaS / IaaS — visão rápida

flowchart LR
  A[Usuário] -->|Usa| B[SaaS<br/>(ex: Gmail)]
  A -->|Desenvolve| C[PaaS<br/>(ex: Heroku)]
  A -->|Gerencia infra| D[IaaS<br/>(ex: EC2)]
  style B fill:#f9f,stroke:#333,stroke-width:1px
  style C fill:#efe,stroke:#333,stroke-width:1px
  style D fill:#eaf,stroke:#333,stroke-width:1px

2) Arquitetura EC2 + EBS + S3 + IAM role (básico)

graph TD
  IAM_ROLE[ IAM Role (S3Access) ] -->|attached| EC2[EC2 Instance]
  EC2 -->|root device| EBS[Amazon EBS Volume]
  EC2 -->|backup| SNAPSHOT[Snapshot -> stored in S3 backend]
  EC2 -->|PUT/GET| S3[Amazon S3 Bucket]
  S3 -->|Lifecycle| Glacier[Glacier/Deep Archive]

📌 Observações finais (respostas às suas perguntas específicas)

Instâncias paradas de outra conta: não existe "pegar" a instância de outro usuário; recursos são isolados por conta. O que você pode usar quando alguém não está usando são Spot Instances (capacidade ociosa da AWS), não a instância de outra conta. Spot é imprevisível e pode ser interrompido; planeje checkpoint e fallback. 
Documentação AWS
+1

Perder a instância Spot a qualquer momento? Sim — dependendo do comportamento escolhido (terminate, stop, hibernate). AWS envia aviso de interrupção ~2 minutos antes. 
Documentação AWS
+1

Reservar por 3 anos: você pode comprar reservas (RIs) por 1 ou 3 anos; hoje as Savings Plans são recomendadas para flexibilidade e economia