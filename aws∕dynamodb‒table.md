# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_dynamodb_table" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/dynamodb-table/v0.4.0"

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
| [aws_dynamodb_table.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_hash_key"></a> [hash\_key](#input\_hash\_key) | Attribute name to be used as primary key (hash key) of the table | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the table to be created in DynamoDB | `string` | n/a | yes |
| <a name="input_attributes"></a> [attributes](#input\_attributes) | Information about attributes used in index (hash and range key) of the table in the format [{'name': 'field\_name', 'type': 'field\_type'}]. All indexes defined for the table (hash key and range key) must mandatorily be contained as elements of this attribute list. | `list(map(string))` | `[]` | no |
| <a name="input_billing_mode"></a> [billing\_mode](#input\_billing\_mode) | Type of billing associated with consumption of items from the created table | `string` | `"PAY_PER_REQUEST"` | no |
| <a name="input_range_key"></a> [range\_key](#input\_range\_key) | Attribute name to be used as second part of the secondary key (range key) of the table | `string` | `null` | no |
| <a name="input_stream_enabled"></a> [stream\_enabled](#input\_stream\_enabled) | Indicates whether DynamoDB Streams is to be enabled (true) or disabled (false). | `bool` | `false` | no |
| <a name="input_stream_view_type"></a> [stream\_view\_type](#input\_stream\_view\_type) | When an item in the table is modified, StreamViewType determines what information is written to the stream for this table. Valid values are: 'NEW\_IMAGE', 'OLD\_IMAGE', 'NEW\_AND\_OLD\_IMAGES', 'KEYS\_ONLY'. | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the DynamoDB table. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_stream_arn"></a> [stream\_arn](#output\_stream\_arn) | ARN of the DynamoDB table stream. |
| <a name="output_table_arn"></a> [table\_arn](#output\_table\_arn) | ARN of the DynamoDB table. |
| <a name="output_table_id"></a> [table\_id](#output\_table\_id) | ID of the DynamoDB table. |
| <a name="output_table_name"></a> [table\_name](#output\_table\_name) | Name of the DynamoDB table. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.4.0` (2025-09-10)

- [PR #31](https://github.com/ThiagoPanini/tfbox/pull/31) - pr(main): Refactoring aws/lambda-layer module
- feat: refactoring aws lambda layer module and improving the way users define layers

## `v0.3.0` (2025-09-09)

- [PR #29](https://github.com/ThiagoPanini/tfbox/pull/29) - pr(main): Adding stream support for dynamodb tables
- feat(aws/dynamodb-table): adding stream support for the module

## `v0.2.0` (2025-07-29)

- [PR #19](https://github.com/ThiagoPanini/tfbox/pull/19) - pr(main): Adding outputs and support for custom user tags
- feat: exposing outputs for each module and implementing user custom tags

## `v0.1.2` (2025-07-10)

- [PR #9](https://github.com/ThiagoPanini/tf-modules-showcase/pull/9) - Translate all Portuguese content to English across the repository
- Translate main documentation and GitHub templates to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>
- Complete translation of all Terraform modules to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>

## `v0.1.1` (2025-03-03)

- [PR #5](https://github.com/ThiagoPanini/tf-modules-showcase/pull/5) - MVP de Módulo para Criação de Roles e Policies IAM
- chore: upgrade de versão do provider AWS
- docs: aprimorando documentação de variável attributes do módulo
- docs: ajustando documentações de variáveis do módulo

## `v0.1.0` (2025-02-19)

- [PR #2](https://github.com/ThiagoPanini/tf-modules-showcase/pull/2) - feat: primeira versão básica e funcional para criação de tabelas no DynamoDB
- feat: incluindo bloco dynamic para definição de atributos da tabela

## `v0.0.1` (2025-02-18)

- [PR #1](https://github.com/ThiagoPanini/tf-modules-showcase/pull/1) - PR: Configuração básica do repositório
- feat: primeira versão funcional de código para criação de tabela no DynamoDB
- fix: ajustando condição da variável billing_mode