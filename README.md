# 🧠 Automação de Tarefas com AWS Lambda e Amazon S3

Este projeto demonstra como automatizar tarefas utilizando o **AWS Lambda** em conjunto com o **Amazon S3**.  
A integração entre esses serviços permite que **eventos de armazenamento (upload, exclusão, modificação)** disparem **funções Lambda** para executar tarefas automaticamente — sem necessidade de servidores.

---

## 🚀 Visão Geral

O **Amazon S3 (Simple Storage Service)** é um serviço de armazenamento de objetos que permite guardar e recuperar qualquer quantidade de dados.  
O **AWS Lambda**, por sua vez, é um serviço de computação *serverless* que executa código **em resposta a eventos**, sem necessidade de gerenciar servidores.

Quando configurados juntos, eles permitem que:
- Um **upload de arquivo em um bucket S3** dispare automaticamente uma **função Lambda**;
- Essa função processe o arquivo (por exemplo: redimensionar uma imagem, validar um CSV, converter um vídeo, etc.);
- E o resultado seja armazenado novamente no S3, enviado a outro serviço ou registrado em logs.

---

## ⚙️ Arquitetura da Solução

Usuário → S3 Bucket → Evento (Upload/Delete) → Lambda Function → Resultado (S3 / DynamoDB / SNS)

**Fluxo de exemplo:**
1. Um usuário faz **upload de um arquivo** em um bucket S3 (`meu-bucket-entrada`).
2. O S3 gera um **evento** e o envia para o **Lambda**.
3. O **Lambda** executa uma função (por exemplo, comprimir ou validar o arquivo).
4. O resultado é armazenado em outro bucket (`meu-bucket-saida`) ou enviado para outro serviço.

---

## 🛠️ Pré-requisitos

Antes de iniciar, você precisará:
- Uma conta na **AWS**;
- Permissões para criar recursos **S3** e **Lambda**;
- O **AWS CLI** configurado localmente (opcional, mas recomendado);
- O **Node.js** ou **Python** instalado (para o código da Lambda).

---

## 🧩 Etapa 1: Criar um Bucket S3

Você pode criar um bucket S3 via **Console AWS** ou **AWS CLI**.

```bash
aws s3 mb s3://meu-bucket-entrada
```

> 💡 *Dica:* Use nomes únicos para buckets, pois eles são globais.

---

## ⚡ Etapa 2: Criar a Função Lambda

Crie uma função Lambda com runtime **Python 3.x** ou **Node.js**.

### Exemplo em Python

```python
import json
import boto3

def lambda_handler(event, context):
    # Comentário: O 'event' contém informações sobre o arquivo que disparou o Lambda.
    s3 = boto3.client('s3')

    # Extrai informações do evento (bucket e nome do arquivo)
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    print(f"Novo arquivo detectado: {key} no bucket {bucket}")

    # Exemplo de processamento: copiar o arquivo para outro bucket
    destino = "meu-bucket-saida"
    s3.copy_object(Bucket=destino, CopySource={'Bucket': bucket, 'Key': key}, Key=key)

    return {
        'statusCode': 200,
        'body': json.dumps(f"Arquivo {key} copiado para {destino}")
    }
```

---

## 🧠 Etapa 3: Adicionar Trigger do S3 ao Lambda

No console da AWS:
1. Vá até sua **função Lambda**.  
2. Clique em **“Add Trigger”** (Adicionar Gatilho).  
3. Selecione **S3** como fonte do evento.  
4. Escolha o bucket `meu-bucket-entrada`.  
5. Em “Event type”, selecione **“All object create events”** (para disparar em uploads).  
6. Salve a configuração.

> 💬 *Comentário:* Agora, toda vez que um arquivo for enviado ao bucket, o Lambda será executado automaticamente.

---

## 🔍 Etapa 4: Testar o Processo

Envie um arquivo para o bucket:

```bash
aws s3 cp arquivo_teste.txt s3://meu-bucket-entrada/
```

Verifique os logs da função Lambda:

```bash
aws logs filter-log-events --log-group-name /aws/lambda/NOME_DA_FUNCAO
```

> 🧾 *Comentário:* Você deve ver nos logs a mensagem informando que o arquivo foi detectado e processado.

---

## 📈 Casos de Uso Comuns

- 🖼️ **Redimensionar imagens automaticamente** ao fazer upload no S3.  
- 📊 **Validar arquivos CSV** e mover os válidos para outro bucket.  
- 🔒 **Criptografar dados** antes de armazenar.  
- 🔔 **Enviar notificações (via SNS ou e-mail)** após upload.  
- 🧹 **Excluir arquivos antigos** ou realizar limpezas automáticas.

---

## 🔐 Boas Práticas

- Use **IAM Roles** com permissões mínimas necessárias (princípio de menor privilégio).  
- Configure **CloudWatch Logs** para monitorar as execuções.  
- Limite o tamanho máximo dos arquivos se o processamento for pesado.  
- Sempre trate erros e exceções dentro da função Lambda.

---

## 🧾 Exemplo de Política IAM (para o Lambda)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::meu-bucket-entrada/*",
        "arn:aws:s3:::meu-bucket-saida/*"
      ]
    }
  ]
}
```

> 💬 *Comentário:* Essa política permite que o Lambda leia arquivos do bucket de entrada e grave no bucket de saída.

---

## 🧰 Tecnologias Utilizadas

- **AWS Lambda** — execução de código sob demanda (*serverless*).  
- **Amazon S3** — armazenamento de objetos e geração de eventos.  
- **AWS CloudWatch** — monitoramento e logs das execuções.  
- **AWS CLI** — automação e testes via linha de comando.  
- **Python / Node.js** — linguagens suportadas para o código Lambda.

---

## ✅ Conclusão

Com a integração entre **S3 e Lambda**, é possível criar pipelines **totalmente automatizados** e **sem servidores**, ideais para processamento de dados, integração de sistemas e automações simples ou complexas.  

Essa abordagem reduz custos, aumenta a escalabilidade e elimina a necessidade de manutenção de servidores.

---

📚 **Referências Oficiais**
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html)
- [AWS CLI Commands Reference](https://docs.aws.amazon.com/cli/latest/reference/)
