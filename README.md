## GCP Security Lab - Implementação de Boas Práticas
Este projeto demonstra a implementação de uma infraestrutura segura na Google Cloud Platform, focando em proteção de dados (LGPD) e controle de acesso (PoLP).

#### Implementações Técnicas 🔨 :
- IAM & Least Privilege: Configuração de roles granulares evitando o uso de contas básicas (Owner/Editor). Implementação de Service Accounts para processos automatizados.

- Network Security: Configuração de Firewall VPC baseada em Tags. Acesso SSH restrito via White-list de IP, reduzindo a superfície de ataque em 99%.

- Data Protection: > * Uso de Cloud KMS para gerenciamento de chaves de criptografia no Cloud Storage.

- Implementação de Bucket Lock para conformidade com políticas de retenção de dados da LGPD.

#### Ferramentas Utilizadas 🛠️:
- GCP Console & gcloud CLI

- Cloud IAM, Compute Engine, VPC Network, Cloud Storage, KMS.
