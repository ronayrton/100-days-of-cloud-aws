# AWS CLI — Day 01

## Criação do Key Pair

```bash
aws ec2 create-key-pair \
  --key-name nautilus-kp \
  --key-type rsa \
  --region us-east-1
```

## Consulta do recurso

```bash
aws ec2 describe-key-pairs \
  --key-names nautilus-kp \
  --region us-east-1
```

## Segurança

O comando de criação retorna material de chave privada.
Esse conteúdo não deve ser armazenado no GitHub.

O comando de consulta é apresentado como procedimento
de verificação do recurso.