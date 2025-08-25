# Relatório do Projeto - Plataforma Virtual de Farmácia na AWS

**Data de Início do Projeto:** 25/08/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Frederico Kanda Fernando  

---

## 📌 1. Introdução
Este projeto tem como objetivo conceber e projetar uma plataforma virtual para uma farmácia fictícia, utilizando a infraestrutura da **Amazon Web Services (AWS)**.  
O desenvolvimento foi realizado com foco em boas práticas de computação em nuvem, segurança, escalabilidade e alta disponibilidade.

---

## 🎯 2. Objetivos do Projeto
- Criar um ambiente em nuvem para hospedar a aplicação de farmácia.
- Garantir disponibilidade, escalabilidade e segurança dos dados.
- Explorar serviços fundamentais da AWS.
- Aplicar conceitos teóricos em um cenário prático.

---

## ☁️ 3. Arquitetura Proposta
### 3.1 Serviços Utilizados
- **Amazon EC2** – Hospedagem de servidores da aplicação.
- **Amazon RDS (MySQL/PostgreSQL)** – Banco de dados relacional.
- **Amazon S3** – Armazenamento de imagens de produtos e backups.
- **Amazon CloudFront** – CDN para entrega rápida de conteúdos estáticos.
- **Amazon VPC** – Rede privada virtual.
- **AWS IAM** – Gerenciamento de permissões e identidades.
- **Amazon Route 53** – Gerenciamento de DNS.
- **AWS CloudWatch** – Monitoramento e alertas.

### 3.2 Diagrama da Arquitetura
*(Inserir diagrama da arquitetura aqui – pode ser feito no Lucidchart, Draw.io ou AWS Architecture Icons)*

---

## 🔐 4. Segurança
- Uso de **IAM Roles e Policies** para controle de permissões.
- Configuração de **Security Groups** e **NACLs** na VPC.
- Criptografia de dados em repouso (S3 e RDS) e em trânsito (HTTPS/SSL).
- Políticas de backup automático no RDS e versionamento no S3.

---

## ⚙️ 5. Implementação
### 5.1 Passos Principais
1. Criação da VPC, subnets públicas e privadas.
2. Configuração do banco de dados no RDS.
3. Deploy da aplicação em instâncias EC2 (Auto Scaling Group + Load Balancer).
4. Integração com S3 para upload de arquivos (imagens de medicamentos, receitas).
5. Configuração de Route 53 para domínio customizado.
6. Implementação de CloudFront para distribuição de conteúdo.
7. Monitoramento com CloudWatch.

### 5.2 Automação
- Uso de **AWS CloudFormation** ou **Terraform** para provisionamento da infraestrutura.

---

## 🛠️ 6. Ferramentas do Processo
### Etapa 1: Provisionamento da Infraestrutura
- **Ferramenta:** AWS CloudFormation  
- **Foco:** Automação da criação e configuração de recursos.  
- **Caso de Uso:** Criar templates que definem VPC, subnets, instâncias EC2 e RDS de forma padronizada e repetível.  

### Etapa 2: Monitoramento e Alertas
- **Ferramenta:** Amazon CloudWatch  
- **Foco:** Observabilidade do ambiente.  
- **Caso de Uso:** Monitorar métricas de desempenho (CPU, memória, tráfego) e configurar alarmes para notificar em caso de falhas ou anomalias.  

### Etapa 3: Entrega de Conteúdo
- **Ferramenta:** Amazon CloudFront  
- **Foco:** Otimização de desempenho e distribuição de conteúdo.  
- **Caso de Uso:** Distribuir imagens e arquivos da farmácia com baixa latência para usuários em diferentes regiões.  

---

## 📊 7. Custos Estimados
- EC2: ~$XX/mês
- RDS: ~$XX/mês
- S3: ~$XX/mês
- CloudFront: ~$XX/mês
- Route 53: ~$XX/mês  
**Total Estimado:** ~$XXX/mês

*(Os valores podem variar conforme o uso e região da AWS.)*

---

## ✅ 8. Resultados e Conclusão
- Ambiente configurado com sucesso na AWS.
- Escalabilidade garantida através de Auto Scaling.
- Alta disponibilidade e redundância.
- Aplicação prática de conceitos de **Cloud Computing**.

---