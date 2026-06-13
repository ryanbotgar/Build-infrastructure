# Infraestrutura como Código com Terraform e AWS

**Aluno:** Ryan Gartlan · **Turma:** T13 · **Data:** 12 de junho de 2026

Provisionamento de uma instância EC2 na AWS utilizando Terraform, seguindo o passo a passo e o vídeo do tutorial oficial da HashiCorp ([AWS - Build Infrastructure](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build)).

## Objetivo

Demonstrar o conceito de Infraestrutura como Código (IaC) usando o Terraform para criar, gerenciar e destruir recursos na nuvem AWS de forma declarativa e versionável, sem provisionamento manual pelo console.

## Ferramentas utilizadas

| Ferramenta | Função |
|------------|--------|
| Terraform CLI (1.2+) | Orquestrador de IaC |
| AWS CLI v2 | Autenticação e verificação de credenciais |
| Conta AWS (Free Tier) | Provedor de nuvem onde a infraestrutura é criada |
| Provider hashicorp/aws (~> 5.92) | Plugin que traduz o código em chamadas à API da AWS |

> **Adaptações em relação ao tutorial:** o tutorial usa a região `us-west-2` e o tipo `t2.micro`, mas utilizei `us-east-2` e `t3.micro` porque `us-east-2` era a única região disponível na minha conta AWS, e o `t2.micro` não estava mais elegível no Free Tier.

## Estrutura do projeto

```
.
├── terraform.tf      # Bloco terraform: versões e providers
├── main.tf           # Provider AWS, data source da AMI e recurso EC2
├── .gitignore        # Ignora estado, credenciais e arquivos locais
├── README.md
└── imagens/          # Prints das etapas
```

---

## Passo a passo executado

### 1. Verificação das ferramentas

Confirmação de que Terraform e AWS CLI estão instalados.

```bash
terraform -version
aws --version
```

![Versões instaladas](./imagens/01-versoes.png)

*Propósito: garantir os pré-requisitos antes de iniciar.*

### 2. Configuração das credenciais AWS

Configuração interativa das credenciais IAM (Access Key, Secret Key, região e formato de saída).

```bash
aws configure
```

![Credenciais configuradas](./imagens/02-credenciais.png)

*Propósito: registrar as credenciais do usuário IAM para que o Terraform e o AWS CLI se autentiquem na API da AWS. Os valores ficam salvos localmente em `~/.aws/credentials`, fora do repositório.*

### 3. Escrita da configuração

Criação dos arquivos `terraform.tf` (versões e provider) e `main.tf` (provider, data source da AMI Ubuntu e recurso EC2).

```bash
cat main.tf terraform.tf
```

![Configuração](./imagens/03-config.png)

*Propósito: declarar de forma legível qual infraestrutura deve existir.*

### 4. Formatação

```bash
terraform fmt
```

![terraform fmt](./imagens/04-fmt.png)

*Propósito: padronizar o estilo dos arquivos conforme a convenção da HashiCorp.*

### 5. Inicialização do workspace

```bash
terraform init
```

![terraform init](./imagens/05-init.png)

*Propósito: baixar o provider AWS e preparar o diretório de trabalho. Gera o arquivo `.terraform.lock.hcl`.*

### 6. Validação

```bash
terraform validate
```

![terraform validate](./imagens/06-validate.png)

*Propósito: checar se a configuração é sintaticamente válida e consistente.*

### 7. Aplicação (criação da infraestrutura)

```bash
terraform apply
```

Revisão do plano de execução e confirmação com `yes`.

![terraform apply - plano](./imagens/07-apply-plano.png)
![terraform apply - concluído](./imagens/08-apply-concluido.png)

*Propósito: criar de fato a instância EC2 na AWS. O Terraform exibe o plano (`+ create`) e, após confirmação, provisiona o recurso. Resultado: `Apply complete! Resources: 1 added`.*

### 8. Inspeção do estado

```bash
terraform state list
terraform show
```

![terraform state list](./imagens/09-state-list.png)

*Propósito: confirmar quais recursos o Terraform está gerenciando, registrados no arquivo `terraform.tfstate`.*

A saída de `terraform show` é extensa; abaixo, os blocos principais. O primeiro print refere-se ao data source da AMI; os dois seguintes, à instância EC2 provisionada.

![terraform show - AMI](./imagens/10-show-ami.png)
![terraform show - instância (parte 1)](./imagens/11-show-instancia-1.png)
![terraform show - instância (parte 2)](./imagens/12-show-instancia-2.png)

---

## Recursos provisionados na nuvem

Esta seção evidencia, pelo console da AWS, os itens relacionados à infraestrutura. O Terraform criou efetivamente a instância EC2 e o volume EBS associado. A instância foi alocada na VPC e na subnet default da conta, que já existiam previamente e não foram criadas pelo Terraform, conforme detalhado na subseção de rede.

| Recurso | Identificador | Detalhes |
|---------|---------------|----------|
| Instância EC2 | `i-0d35703cb026d0198` | Nome `learn-terraform`, tipo `t3.micro`, estado *running* |
| AMI | Ubuntu 24.04 Noble | Data source `data.aws_ami.ubuntu` |
| Região / AZ | `us-east-2` / `us-east-2c` | Única região disponível na conta |
| IP público | `18.221.122.37` | Atribuído automaticamente |
| VPC | `vpc-090d253435cbc147f` | VPC padrão da região |
| Subnet | `subnet-0ef59e03d9cb2d03b` | Subnet pública associada |
| Volume EBS | 8 GB (`gp3`) | Disco raiz anexado à instância |
| Security group | Associado à instância | Regras de tráfego de entrada e saída |

### Instância EC2

Instância `learn-terraform` em execução, do tipo `t3.micro`, na região `us-east-2`.

![Instância EC2 no console](./imagens/13-ec2-console.png)

*Detalhes: ID da instância, AMI (Ubuntu 24.04), tipo, IP público e estado "running".*

### Detalhes da instância

![Detalhes da EC2](./imagens/14-ec2-detalhes.png)

*Confirmação do Instance ID, IP público, AZ, tipo `t3.micro`, VPC, subnet e security group.*

### Armazenamento (volume EBS)

![Storage da EC2 - parte 1](./imagens/15-ec2-storage-1.png)
![Storage da EC2 - parte 2](./imagens/16-ec2-storage-2.png)

*Volume EBS de 8GB (gp3) anexado automaticamente à instância como disco raiz.*

### Segurança (security group)

![Security da EC2](./imagens/17-ec2-security.png)

*Security group associado à instância, controlando o tráfego de rede de entrada e saída.*

### Rede (VPC e subnet)

A instância EC2 foi provisionada dentro da VPC default da conta AWS. É importante notar que a VPC e a subnet não foram criadas pelo Terraform: elas já existiam na conta (toda conta AWS nova inclui uma VPC default). O código Terraform apenas associou a instância a essa rede preexistente. Os recursos efetivamente criados pelo Terraform foram a instância EC2 e seu volume EBS.

![VPC no console](./imagens/18-vpc.png)

*VPC default da conta, onde a instância foi alocada.*

![Subnet no console](./imagens/19-subnet.png)

*Subnet em que a instância foi posicionada, dentro da VPC default.*

---

## Destruição da infraestrutura

Após a coleta das evidências, os recursos foram removidos para evitar custos.

```bash
terraform destroy
```

![terraform destroy - parte 1](./imagens/20-destroy-1.png)
![terraform destroy - parte 2](./imagens/21-destroy-2.png)

*Propósito: eliminar todos os recursos provisionados, deixando a conta limpa.*

---

## Conclusão

O Terraform permitiu criar, inspecionar e destruir uma instância EC2 de forma totalmente declarativa, demonstrando os benefícios da Infraestrutura como Código: reprodutibilidade, versionamento e gerenciamento do ciclo de vida dos recursos em um único fluxo.
