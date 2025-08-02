# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_sns_topic" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/sns-topic/v0.0.1"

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
| [aws_sns_topic.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic) | resource |
| [aws_sns_topic_data_protection_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_data_protection_policy) | resource |
| [aws_sns_topic_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_policy) | resource |
| [aws_sns_topic_subscription.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_name"></a> [name](#input\_name) | Name of the SNS topic. | `string` | n/a | yes |
| <a name="input_content_based_deduplication"></a> [content\_based\_deduplication](#input\_content\_based\_deduplication) | Enable content-based deduplication for FIFO topics. | `bool` | `false` | no |
| <a name="input_create_data_protection_policy"></a> [create\_data\_protection\_policy](#input\_create\_data\_protection\_policy) | Whether to create a data protection policy. | `bool` | `false` | no |
| <a name="input_create_topic_policy"></a> [create\_topic\_policy](#input\_create\_topic\_policy) | Whether to create a topic policy. | `bool` | `false` | no |
| <a name="input_data_protection_policy"></a> [data\_protection\_policy](#input\_data\_protection\_policy) | Inline data protection policy JSON. | `string` | `null` | no |
| <a name="input_data_protection_policy_file_path"></a> [data\_protection\_policy\_file\_path](#input\_data\_protection\_policy\_file\_path) | Path to data protection policy JSON file. | `string` | `null` | no |
| <a name="input_display_name"></a> [display\_name](#input\_display\_name) | Display name for the SNS topic. | `string` | `null` | no |
| <a name="input_fifo_topic"></a> [fifo\_topic](#input\_fifo\_topic) | Whether this is a FIFO topic. | `bool` | `false` | no |
| <a name="input_kms_master_key_id"></a> [kms\_master\_key\_id](#input\_kms\_master\_key\_id) | KMS key ID for encryption. | `string` | `null` | no |
| <a name="input_subscriptions"></a> [subscriptions](#input\_subscriptions) | List of subscription objects. | <pre>list(object({<br/>    protocol               = string<br/>    endpoint               = string<br/>    endpoint_auto_confirms = optional(bool, false)<br/>    raw_message_delivery   = optional(bool, false)<br/>  }))</pre> | `[]` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the SNS topic. | `map(string)` | `{}` | no |
| <a name="input_topic_policy"></a> [topic\_policy](#input\_topic\_policy) | Inline topic policy JSON. | `string` | `null` | no |
| <a name="input_topic_policy_file_path"></a> [topic\_policy\_file\_path](#input\_topic\_policy\_file\_path) | Path to topic policy JSON file. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_topic_arn"></a> [topic\_arn](#output\_topic\_arn) | ARN of the SNS topic. |
| <a name="output_topic_id"></a> [topic\_id](#output\_topic\_id) | ID of the SNS topic. |
| <a name="output_topic_name"></a> [topic\_name](#output\_topic\_name) | Name of the SNS topic. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2025-08-02)

- [PR #21](https://github.com/ThiagoPanini/tfbox/pull/21) - pr(main): refs/heads/feature/sns-topic-module -> main
- feat(SNSTopic): publishing aws/sns-topic v0.0.1