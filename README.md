# StackComAWSDesafioCodeGirls
# Primeira Stack com AWS CloudFormation

Este repositório documenta uma **primeira experiência prática com o AWS CloudFormation**, serviço da AWS que permite **criar e gerenciar infraestrutura como código (IaC)**.  
O objetivo foi compreender na prática o ciclo completo de **definição, implantação e gerenciamento de uma stack** na nuvem da AWS.

---

## O que é o AWS CloudFormation?

O **AWS CloudFormation** é um serviço que permite **provisionar e configurar recursos da AWS automaticamente**, a partir de **templates declarativos** escritos em **YAML** ou **JSON**.  
Ele elimina a necessidade de criar recursos manualmente pelo console, garantindo **padronização, reprodutibilidade e controle de versão** da infraestrutura.

---

## Objetivo do Projeto

- Criar e implantar uma **Stack básica** na AWS usando um template CloudFormation.
- Compreender os principais conceitos: **Stack, Template, Recursos, Parâmetros, Saídas**.
- Observar como o CloudFormation gerencia o **ciclo de vida completo da infraestrutura**.

---

## Passos da Implementação

### 1. Criação do Template
O template define os recursos da infraestrutura.  
Para este projeto, utilizei um exemplo simples que cria:
- Uma **instância EC2**
- Um **Security Group**
- Um **par de chaves (KeyPair)** já existente na conta

**Exemplo (YAML):**

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Minha primeira Stack com AWS CloudFormation"

Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Permitir acesso SSH
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      KeyName: minha-chave-aws
      ImageId: ami-0c55b159cbfafe1f0
      SecurityGroups:
        - !Ref MySecurityGroup
#simulado com inteligência artificial.
