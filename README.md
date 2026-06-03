# Gerenciamento de Instâncias EC2 na AWS

Anotações do laboratório prático sobre EC2 — DIO.

---

## O que é EC2?

**Amazon EC2 (Elastic Compute Cloud)** é o serviço da AWS que permite criar servidores virtuais na nuvem. Em vez de comprar um servidor físico, você aluga um por tempo de uso e desliga quando não precisar mais.

---

## Fluxo de Acesso a uma Instância

O diagrama [`ec2-architecture.drawio`](./ec2-architecture.drawio) ilustra as 5 etapas do fluxo básico:

```
Usuário → Internet Gateway → Security Group → Instância EC2 → Volume EBS
```

### ① Usuário
Quem inicia a conexão. Pode ser uma pessoa acessando um site ou um sistema fazendo uma requisição.

### ② Internet Gateway
A "porta de entrada" da AWS. Recebe o tráfego vindo da internet e o direciona para dentro da sua infraestrutura na nuvem.

### ③ Security Group
O firewall da instância. Define quais conexões são permitidas ou bloqueadas por número de porta:

| Porta | Protocolo | Para que serve |
|-------|-----------|----------------|
| 22 | SSH | Acesso ao terminal do servidor |
| 80 | HTTP | Sites sem criptografia |
| 443 | HTTPS | Sites com criptografia |

### ④ Instância EC2
O servidor virtual em si. Recebe a requisição e a processa. Você escolhe o sistema operacional (ex: Amazon Linux, Ubuntu) e o tamanho (ex: `t2.micro`).

### ⑤ Volume EBS
O disco do servidor. Armazena os dados de forma persistente — os arquivos continuam salvos mesmo se a instância for reiniciada.

---

## Como visualizar o diagrama

1. Acesse [app.diagrams.net](https://app.diagrams.net/)
2. Clique em **File → Open from → Device**
3. Selecione o arquivo `ec2-architecture.drawio`

---

## Referências

- [Documentação AWS EC2](https://docs.aws.amazon.com/pt_br/ec2/)
- [Free Tier AWS](https://aws.amazon.com/pt/free/)

---

*Laboratório prático — DIO | AWS EC2*