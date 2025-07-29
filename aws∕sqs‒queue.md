# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_sqs_queue" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/sqs-queue/v0.2.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.9 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 5.50 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | ~> 5.50 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_sqs_queue.dlq](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) | resource |
| [aws_sqs_queue.source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) | resource |
| [aws_sqs_queue_redrive_allow_policy.dlq_redrive_allow_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_redrive_allow_policy) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_name"></a> [name](#input\_name) | Name of the SQS queue to be created. | `string` | n/a | yes |
| <a name="input_access_policy"></a> [access\_policy](#input\_access\_policy) | The access policy for the SQS queue. This is required if access\_policy\_configuration\_type is 'inline'. | `string` | `""` | no |
| <a name="input_access_policy_configuration_type"></a> [access\_policy\_configuration\_type](#input\_access\_policy\_configuration\_type) | Type of access policy configuration. Can be 'inline' or 'file'. | `string` | `"file"` | no |
| <a name="input_access_policy_file_path"></a> [access\_policy\_file\_path](#input\_access\_policy\_file\_path) | The file path for the access policy if access\_policy\_configuration\_type is 'file'. | `string` | `""` | no |
| <a name="input_content_based_deduplication"></a> [content\_based\_deduplication](#input\_content\_based\_deduplication) | Enables content-based deduplication for FIFO queues. | `bool` | `false` | no |
| <a name="input_copy_dlq_config_from_source_queue"></a> [copy\_dlq\_config\_from\_source\_queue](#input\_copy\_dlq\_config\_from\_source\_queue) | Whether to copy the source queue's configuration to the dead-letter queue. If true, the DLQ will inherit the source queue's settings such as visibility timeout, message retention, etc. If false, users need to configure DLQ settings separately through variables provided. | `bool` | `false` | no |
| <a name="input_create_access_policy"></a> [create\_access\_policy](#input\_create\_access\_policy) | Boolean to enable creation of access policy for the SQS queue. | `bool` | `false` | no |
| <a name="input_create_dead_letter_queue"></a> [create\_dead\_letter\_queue](#input\_create\_dead\_letter\_queue) | Whether to create and attach a dead letter queue. | `bool` | `true` | no |
| <a name="input_create_fifo_queue"></a> [create\_fifo\_queue](#input\_create\_fifo\_queue) | Boolean to create FIFO queue. | `bool` | `false` | no |
| <a name="input_deduplication_scope"></a> [deduplication\_scope](#input\_deduplication\_scope) | The deduplication scope for FIFO queues. Can be 'messageGroup' or 'queue'. | `string` | `"messageGroup"` | no |
| <a name="input_delay_seconds"></a> [delay\_seconds](#input\_delay\_seconds) | The time, in seconds, that the delivery of all messages in the queue will be delayed. Any messages sent to the queue remain invisible to consumers for the duration of the delay period | `number` | `0` | no |
| <a name="input_dlq_content_based_deduplication"></a> [dlq\_content\_based\_deduplication](#input\_dlq\_content\_based\_deduplication) | Enables content-based deduplication for DLQ FIFO queues. | `bool` | `false` | no |
| <a name="input_dlq_deduplication_scope"></a> [dlq\_deduplication\_scope](#input\_dlq\_deduplication\_scope) | The deduplication scope for DLQ FIFO queues. Can be 'messageGroup' or 'queue'. | `string` | `"messageGroup"` | no |
| <a name="input_dlq_delay_seconds"></a> [dlq\_delay\_seconds](#input\_dlq\_delay\_seconds) | The time, in seconds, that the delivery of all messages in the DLQ will be delayed. Any messages sent to the queue remain invisible to consumers for the duration of the delay period | `number` | `0` | no |
| <a name="input_dlq_fifo_throughput_limit"></a> [dlq\_fifo\_throughput\_limit](#input\_dlq\_fifo\_throughput\_limit) | The throughput limit for DLQ FIFO queues. Can be 'perMessageGroupId' or 'perQueue'. | `string` | `"perQueue"` | no |
| <a name="input_dlq_kms_data_key_reuse_period_seconds"></a> [dlq\_kms\_data\_key\_reuse\_period\_seconds](#input\_dlq\_kms\_data\_key\_reuse\_period\_seconds) | The length of time, in seconds, for which the KMS data key is cached. This is only applicable if KMS master key is used. | `number` | `300` | no |
| <a name="input_dlq_kms_master_key_id"></a> [dlq\_kms\_master\_key\_id](#input\_dlq\_kms\_master\_key\_id) | The ID of the KMS master key used for server-side encryption (SSE) if SQS managed SSE is not enabled for DLQ. | `string` | `""` | no |
| <a name="input_dlq_max_message_size"></a> [dlq\_max\_message\_size](#input\_dlq\_max\_message\_size) | The limit of how many bytes a message can contain before Amazon SQS rejects it. | `number` | `262144` | no |
| <a name="input_dlq_message_retention_seconds"></a> [dlq\_message\_retention\_seconds](#input\_dlq\_message\_retention\_seconds) | The length of time, in seconds, that Amazon SQS retains a message that does not get deleted. | `number` | `345600` | no |
| <a name="input_dlq_receive_wait_time_seconds"></a> [dlq\_receive\_wait\_time\_seconds](#input\_dlq\_receive\_wait\_time\_seconds) | The time for which a ReceiveMessage call will wait for a message to arrive. In other words, the maximum amount of time that polling will wait for messages to become available to receive. | `number` | `0` | no |
| <a name="input_dlq_sqs_managed_sse_enabled"></a> [dlq\_sqs\_managed\_sse\_enabled](#input\_dlq\_sqs\_managed\_sse\_enabled) | Boolean to enable SQS managed server-side encryption (SSE) for DLQ. | `bool` | `false` | no |
| <a name="input_dlq_visibility_timeout_seconds"></a> [dlq\_visibility\_timeout\_seconds](#input\_dlq\_visibility\_timeout\_seconds) | The visibility timeout for the queue (in seconds). Visibility timeout sets the length of time that a message received from a queue (by one consumer) will not be visible to the other message consumers. | `number` | `30` | no |
| <a name="input_fifo_throughput_limit"></a> [fifo\_throughput\_limit](#input\_fifo\_throughput\_limit) | The throughput limit for FIFO queues. Can be 'perMessageGroupId' or 'perQueue'. | `string` | `"perQueue"` | no |
| <a name="input_kms_data_key_reuse_period_seconds"></a> [kms\_data\_key\_reuse\_period\_seconds](#input\_kms\_data\_key\_reuse\_period\_seconds) | The length of time, in seconds, for which the KMS data key is cached. This is only applicable if KMS master key is used. | `number` | `300` | no |
| <a name="input_kms_master_key_id"></a> [kms\_master\_key\_id](#input\_kms\_master\_key\_id) | The ID of the KMS master key used for server-side encryption (SSE) if SQS managed SSE is not enabled. | `string` | `""` | no |
| <a name="input_max_message_size"></a> [max\_message\_size](#input\_max\_message\_size) | The limit of how many bytes a message can contain before Amazon SQS rejects it. | `number` | `262144` | no |
| <a name="input_max_receive_count"></a> [max\_receive\_count](#input\_max\_receive\_count) | The number of times a message is delivered to the source queue before being moved to the dead-letter queue. | `number` | `5` | no |
| <a name="input_message_retention_seconds"></a> [message\_retention\_seconds](#input\_message\_retention\_seconds) | The length of time, in seconds, that Amazon SQS retains a message that does not get deleted. | `number` | `345600` | no |
| <a name="input_receive_wait_time_seconds"></a> [receive\_wait\_time\_seconds](#input\_receive\_wait\_time\_seconds) | The time for which a ReceiveMessage call will wait for a message to arrive. In other words, the maximum amount of time that polling will wait for messages to become available to receive. | `number` | `0` | no |
| <a name="input_sqs_managed_sse_enabled"></a> [sqs\_managed\_sse\_enabled](#input\_sqs\_managed\_sse\_enabled) | Boolean to enable SQS managed server-side encryption (SSE). | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the SQS queue(s). | `map(string)` | `{}` | no |
| <a name="input_visibility_timeout_seconds"></a> [visibility\_timeout\_seconds](#input\_visibility\_timeout\_seconds) | The visibility timeout for the queue (in seconds). Visibility timeout sets the length of time that a message received from a queue (by one consumer) will not be visible to the other message consumers. | `number` | `30` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_dlq_arn"></a> [dlq\_arn](#output\_dlq\_arn) | ARN of the dead-letter queue, if created. |
| <a name="output_queue_arn"></a> [queue\_arn](#output\_queue\_arn) | ARN of the SQS queue. |
| <a name="output_queue_name"></a> [queue\_name](#output\_queue\_name) | Name of the SQS queue. |
| <a name="output_queue_url"></a> [queue\_url](#output\_queue\_url) | URL of the SQS queue. |

<!-- END_TF_DOCS -->

# Changelog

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