# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_sns_topic" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/sns-topic/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates a standard or FIFO SNS topic and, optionally, its subscriptions and its
access policy.

Messages are encrypted with the AWS managed key of SNS. AWS services that
publish to topics, such as CloudWatch, EventBridge and S3, cannot use that
key: for them, set `encryption` to a KMS key whose policy allows the service.
`encryption` also turns encryption off.

The module does not open the subscribed endpoints to the topic. The policy
that lets it send to a queue, or invoke a function, belongs with them. A
subscription by email, or to an HTTP endpoint that does not confirm by itself,
only delivers after the recipient confirms it.

A FIFO topic only delivers to SQS queues.

The access policy may name the topic it belongs to, through the `arn` output
of this module.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.15 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.0 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_sns_topic.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic) | resource |
| [aws_sns_topic_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_policy) | resource |
| [aws_sns_topic_subscription.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Topic name, without the .fifo suffix, which the module appends to FIFO topics. | `string` | n/a | yes |
| <a name="input_access_policy"></a> [access\_policy](#input\_access\_policy) | Access policy of the topic, or null for the one SNS creates, which only serves the account that owns the topic. Set exactly one attribute.<br/><br/>- `json`: policy document. It may refer to the outputs of this module, such as the topic ARN.<br/>- `file`: path of a file with the policy document. | <pre>object({<br/>    json = optional(string)<br/>    file = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_display_name"></a> [display\_name](#input\_display\_name) | Sender name of the email notifications, with up to 100 characters. | `string` | `""` | no |
| <a name="input_encryption"></a> [encryption](#input\_encryption) | Encryption at rest, with the AWS managed key of SNS (`alias/aws/sns`) by default.<br/><br/>- `enabled`: set to false to store the messages unencrypted.<br/>- `kms_key_id`: ID, ARN or alias of the KMS key that replaces the AWS managed one. | <pre>object({<br/>    enabled    = optional(bool, true)<br/>    kms_key_id = optional(string)<br/>  })</pre> | `{}` | no |
| <a name="input_fifo"></a> [fifo](#input\_fifo) | FIFO options, or null to create a standard topic.<br/><br/>- `content_based_deduplication`: whether SNS derives the deduplication ID from the message body. | <pre>object({<br/>    content_based_deduplication = optional(bool, false)<br/>  })</pre> | `null` | no |
| <a name="input_subscriptions"></a> [subscriptions](#input\_subscriptions) | Subscriptions of the topic, by a key that identifies each one in the state. To rename a key, use `terraform state mv` first: SNS takes the old and the new subscription as the same one, and the apply may delete it.<br/><br/>- `protocol`: `sqs`, `lambda`, `http`, `https` or `email`. A FIFO topic only accepts `sqs`.<br/>- `endpoint`: ARN of the queue or of the function, URL or email address.<br/>- `endpoint_auto_confirms`: whether an `http` or `https` endpoint confirms the subscription by itself. When true, the apply waits for the confirmation. Defaults to false.<br/>- `raw_message_delivery`: whether an `sqs`, `http` or `https` endpoint receives the message as it was published, without the SNS metadata around it. Defaults to false. | <pre>map(object({<br/>    protocol               = string<br/>    endpoint               = string<br/>    endpoint_auto_confirms = optional(bool, false)<br/>    raw_message_delivery   = optional(bool, false)<br/>  }))</pre> | `{}` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the topic. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Topic ARN. |
| <a name="output_id"></a> [id](#output\_id) | Topic ID, which SNS makes equal to the ARN. |
| <a name="output_name"></a> [name](#output\_name) | Topic name, with the .fifo suffix when the topic is FIFO. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-12-26)

- :twisted_rightwards_arrows:**[PR #199](https://github.com/ThiagoPanini/tfbox/pull/199)** - ci: aplica a retrospectiva do load-balancer e recusa atributo nulo na escala do ecs-service
- refactor(sns-topic): move para locals.tf o sufixo que dois arquivos usam<br><br>O sufixo `.fifo` é usado no nome do tópico e na validação de `name`. Só a organização do código muda: nenhum recurso, variável ou output é alterado.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#199 -->

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- refactor(sns-topic): move o módulo para modules/aws/sns-topic<br><br>O endereço do módulo no Git e as tags não mudam.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(sns-topic)!: reconstrói o tópico, criptografado por padrão e com assinaturas por chave<br><br>As mensagens passam a ser criptografadas por padrão, com a chave da AWS para o SNS. Serviços da AWS que publicam no tópico, como CloudWatch, EventBridge e S3, não usam essa chave: para eles, informe em `encryption` uma chave KMS que os autorize. O tópico FIFO passa a funcionar, com o sufixo `.fifo` acrescentado pelo módulo.<br><br>Variáveis que mudaram:<br>- `fifo_topic` e `content_based_deduplication`: `fifo`<br>- `kms_master_key_id`: `encryption`<br>- `create_topic_policy` e `topic_policy*`: `access_policy`<br>- `create_data_protection_policy` e `data_protection_policy*`: `data_protection_policy`, agora um objeto e só em tópico padrão<br>- `subscriptions`: um mapa, em que a chave identifica a assinatura, no lugar da lista<br><br>Os outputs são `name`, `arn` e `id`. O módulo exige Terraform 1.15 e provider AWS 6.0.<br><br>Atualizar a partir da 0.x mantém o tópico, mas muda o endereço das assinaturas no state. Mova cada uma com `terraform state mv` antes do apply: o SNS trata a antiga e a nova como a mesma assinatura, e o apply pode apagá-la.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(sns-topic)!: retira a política de proteção de dados<br><br>A variável `data_protection_policy` deixa de existir. A AWS fechou o recurso para clientes novos em 30 de abril de 2026 e não o oferece em todas as regiões. Quem já o usa pode criar a política fora do módulo, com `aws_sns_topic_data_protection_policy` e o output `arn`.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

## `v0.0.1` (2025-08-02)

- [PR #21](https://github.com/ThiagoPanini/tfbox/pull/21) - pr(main): refs/heads/feature/sns-topic-module -> main
- feat(SNSTopic): publishing aws/sns-topic v0.0.1