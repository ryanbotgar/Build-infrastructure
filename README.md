# Infraestrutura como Código com Terraform e AWS

Provisionamento de uma instância EC2 na AWS utilizando Terraform, seguindo o tutorial oficial da HashiCorp ([AWS - Build Infrastructure](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build)).

## Objetivo

Demonstrar o conceito de Infraestrutura como Código (IaC) usando o Terraform para criar, gerenciar e destruir recursos na nuvem AWS de forma declarativa e versionável, sem provisionamento manual pelo console.

## Ferramentas utilizadas

| Ferramenta | Função |
|------------|--------|
| Terraform CLI (1.2+) | Orquestrador de IaC |
| AWS CLI v2 | Autenticação e verificação de credenciais |
| Conta AWS (Free Tier) | Provedor de nuvem onde a infraestrutura é criada |
| Provider hashicorp/aws (~> 5.92) | Plugin que traduz o código em chamadas à API da AWS |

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

Autenticação do provider com as credenciais do usuário IAM.

```bash
aws configure list
```

![Credenciais configuradas](./imagens/02-credenciais.png)

*Propósito: permitir que o Terraform se autentique na API da AWS. As credenciais ficam fora do repositório, em `~/.aws/credentials`.*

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

Esta seção evidencia, pelo console da AWS, os itens criados via Terraform. A partir de uma única declaração de instância EC2, o Terraform provisionou também os recursos de rede e armazenamento associados (VPC, subnet, security group e volume EBS).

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

---

## Destruição da infraestrutura

Após a coleta das evidências, os recursos foram removidos para evitar custos.

```bash
terraform destroy
```

![terraform destroy - parte 1](./imagens/18-destroy-1.png)
![terraform destroy - parte 2](./imagens/19-destroy-2.png)

*Propósito: eliminar todos os recursos provisionados, deixando a conta limpa.*

---

## Conclusão

O Terraform permitiu criar, inspecionar e destruir uma instância EC2 de forma totalmente declarativa, demonstrando os benefícios da Infraestrutura como Código: reprodutibilidade, versionamento e gerenciamento do ciclo de vida dos recursos em um único fluxo.
