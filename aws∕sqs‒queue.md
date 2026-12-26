# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_sqs_queue" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/sqs-queue/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates a standard or FIFO SQS queue and, optionally, its dead-letter queue
and its access policy.

Messages are encrypted with the key managed by SQS. Set `encryption` to use a
KMS key or to turn encryption off. The dead-letter queue is always encrypted
like the main queue.

The dead-letter queue has the name and the type of the main queue
(`<name>-dlq`), takes from it every setting left out of `dead_letter_queue` and
accepts messages from no other queue. In a standard queue, a message expires
counting from when it was first sent, so keep messages longer in the
dead-letter queue than in the main one.

The access policy may name the queue it belongs to, through the `arn` output
of this module.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.15 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.8 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.8 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_sqs_queue.dead_letter](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) | resource |
| [aws_sqs_queue.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) | resource |
| [aws_sqs_queue_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_policy) | resource |
| [aws_sqs_queue_redrive_allow_policy.dead_letter](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_redrive_allow_policy) | resource |
| [aws_sqs_queue_redrive_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_redrive_policy) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Queue name, without the .fifo suffix, which the module appends to FIFO queues. | `string` | n/a | yes |
| <a name="input_access_policy"></a> [access\_policy](#input\_access\_policy) | Access policy of the queue, or null to leave access to IAM policies only. Set exactly one attribute.<br/><br/>- `json`: policy document. It may refer to the outputs of this module, such as the queue ARN.<br/>- `file`: path of a file with the policy document. | <pre>object({<br/>    json = optional(string)<br/>    file = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_dead_letter_queue"></a> [dead\_letter\_queue](#input\_dead\_letter\_queue) | Dead-letter queue settings, or null to create none. An omitted attribute takes the value of the main queue.<br/><br/>- `max_receive_count`: times a message is received before it is moved, from 1 to 1000. Defaults to 5.<br/>- The others have the meaning and the limits of the variables of the same name. `fifo` replaces all the FIFO options at once and is only accepted when the main queue is FIFO. | <pre>object({<br/>    max_receive_count          = optional(number, 5)<br/>    visibility_timeout_seconds = optional(number)<br/>    message_retention_seconds  = optional(number)<br/>    delay_seconds              = optional(number)<br/>    max_message_size           = optional(number)<br/>    receive_wait_time_seconds  = optional(number)<br/>    fifo = optional(object({<br/>      content_based_deduplication = optional(bool, false)<br/>      deduplication_scope         = optional(string, "messageGroup")<br/>      throughput_limit            = optional(string, "perQueue")<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_delay_seconds"></a> [delay\_seconds](#input\_delay\_seconds) | Time a new message stays hidden from every consumer, from 0 to 900 seconds (15 minutes). | `number` | `0` | no |
| <a name="input_encryption"></a> [encryption](#input\_encryption) | Encryption at rest, with the key managed by SQS by default. It also applies to the dead-letter queue.<br/><br/>- `enabled`: set to false to store the messages unencrypted.<br/>- `kms_key_id`: ID, ARN or alias of the KMS key that replaces the one managed by SQS.<br/>- `kms_data_key_reuse_period_seconds`: time SQS reuses a data key before calling KMS again, from 60 to 86400 seconds (24 hours). Only used with `kms_key_id`. | <pre>object({<br/>    enabled                           = optional(bool, true)<br/>    kms_key_id                        = optional(string)<br/>    kms_data_key_reuse_period_seconds = optional(number, 300)<br/>  })</pre> | `{}` | no |
| <a name="input_fifo"></a> [fifo](#input\_fifo) | FIFO options, or null to create a standard queue.<br/><br/>- `content_based_deduplication`: whether SQS derives the deduplication ID from the message body.<br/>- `deduplication_scope`: `messageGroup` or `queue`.<br/>- `throughput_limit`: `perQueue`, or `perMessageGroupId` for high throughput, which requires the `messageGroup` scope. | <pre>object({<br/>    content_based_deduplication = optional(bool, false)<br/>    deduplication_scope         = optional(string, "messageGroup")<br/>    throughput_limit            = optional(string, "perQueue")<br/>  })</pre> | `null` | no |
| <a name="input_max_message_size"></a> [max\_message\_size](#input\_max\_message\_size) | Largest message accepted, from 1024 to 1048576 bytes (1 MiB). | `number` | `262144` | no |
| <a name="input_message_retention_seconds"></a> [message\_retention\_seconds](#input\_message\_retention\_seconds) | Time SQS keeps a message that is not deleted, from 60 to 1209600 seconds (14 days). | `number` | `345600` | no |
| <a name="input_receive_wait_time_seconds"></a> [receive\_wait\_time\_seconds](#input\_receive\_wait\_time\_seconds) | Time a receive call waits for a message to arrive, from 0 to 20 seconds. Long polling is on when it is not 0. | `number` | `0` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of both queues. | `map(string)` | `{}` | no |
| <a name="input_visibility_timeout_seconds"></a> [visibility\_timeout\_seconds](#input\_visibility\_timeout\_seconds) | Time a received message stays hidden from other consumers, from 0 to 43200 seconds (12 hours). | `number` | `30` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Queue ARN. |
| <a name="output_dead_letter_queue_arn"></a> [dead\_letter\_queue\_arn](#output\_dead\_letter\_queue\_arn) | Dead-letter queue ARN, or null when there is none. |
| <a name="output_name"></a> [name](#output\_name) | Queue name, with the .fifo suffix when the queue is FIFO. |
| <a name="output_url"></a> [url](#output\_url) | Queue URL, which the SQS API uses to identify the queue. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-12-26)

- :twisted_rightwards_arrows:**[PR #199](https://github.com/ThiagoPanini/tfbox/pull/199)** - ci: aplica a retrospectiva do load-balancer e recusa atributo nulo na escala do ecs-service
- refactor(sqs-queue): move para locals.tf o sufixo que dois arquivos usam<br><br>O sufixo `.fifo` é usado no nome das filas e na validação de `name`. Só a organização do código muda: nenhum recurso, variável ou output é alterado.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#199 -->

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- feat(sqs-queue)!: reconstrói a fila, criptografada por padrão e com opções em objetos<br><br>As mensagens passam a ser criptografadas por padrão, com a chave gerenciada pelo SQS. A fila de mensagens mortas só é criada quando pedida. O tamanho máximo de mensagem vai até 1 MiB.<br><br>Variáveis que mudaram:<br>- opções de FIFO: `fifo`<br>- `sqs_managed_sse_enabled` e `kms_*`: `encryption`<br>- `create_access_policy` e `access_policy_*`: `access_policy`<br>- `create_dead_letter_queue`, `max_receive_count` e `dlq_*`: `dead_letter_queue`, em que todo atributo omitido vem da fila principal<br><br>Os outputs são `name`, `arn`, `url` e `dead_letter_queue_arn`. O módulo exige Terraform 1.15 e provider AWS 6.8.<br><br>Atualizar a partir da 0.x recria as filas, porque os endereços dos recursos mudaram.<br><br>O código passa para modules/aws/sqs-queue. O endereço do módulo no Git não muda.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

## `v0.2.0` (2025-07-29)

- [PR #19](https://github.com/ThiagoPanini/tfbox/pull/19) - pr(main): Adding outputs and support for custom user tags
- feat: exposing outputs for each module and implementing user custom tags
- fix(SQSQueue): fixing dlq_arn output

## `v0.1.0` (2025-07-21)

- [PR #18](https://github.com/ThiagoPanini/tfbox/pull/18) - pr(main): Enabling DLQ queue config copying params from source queue
- feat(SQSQueue): enabling a feature to copy dlq config from source queue

## `v0.0.1` (2025-07-21)

- [PR #17](https://github.com/ThiagoPanini/tfbox/pull/17) - pr(main): Release SQS Queue Module v0.0.1
- feat(SQSQueue): starting the module development
- wip(SQSQueue): including validations on variables
- feat(SQSQueue): finished the aws/sqs-queue module