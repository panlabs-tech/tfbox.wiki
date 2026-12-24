# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_dynamodb_table" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/dynamodb-table/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates a DynamoDB table and, optionally, its stream.

The table is paid per request. Set `provisioned_capacity` to reserve capacity
instead. The module keeps the reserved capacity at the given values, so it does
not work with Application Auto Scaling.

Changing the name of the table or of a key replaces the table and deletes its
items. The type of a key is only applied when the table is created: changing it
later has no effect.

DynamoDB always encrypts the items, here with the key it owns. The module does
not turn on point-in-time recovery or deletion protection.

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
| [aws_dynamodb_table.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Table name. | `string` | n/a | yes |
| <a name="input_partition_key"></a> [partition\_key](#input\_partition\_key) | Partition key.<br/><br/>- `name`: name of the attribute.<br/>- `type`: `S` for string, `N` for number or `B` for binary. Defaults to `S`. | <pre>object({<br/>    name = string<br/>    type = optional(string, "S")<br/>  })</pre> | n/a | yes |
| <a name="input_provisioned_capacity"></a> [provisioned\_capacity](#input\_provisioned\_capacity) | Capacity to reserve and pay for by the hour, or null to pay per request.<br/><br/>- `read_units`: read capacity units, at least 1.<br/>- `write_units`: write capacity units, at least 1. | <pre>object({<br/>    read_units  = number<br/>    write_units = number<br/>  })</pre> | `null` | no |
| <a name="input_sort_key"></a> [sort\_key](#input\_sort\_key) | Sort key, or null when the partition key alone identifies an item.<br/><br/>- `name`: name of the attribute.<br/>- `type`: `S` for string, `N` for number or `B` for binary. Defaults to `S`. | <pre>object({<br/>    name = string<br/>    type = optional(string, "S")<br/>  })</pre> | `null` | no |
| <a name="input_stream"></a> [stream](#input\_stream) | Stream with the changes of the items, or null to have none.<br/><br/>- `view_type`: what a record carries. `KEYS_ONLY`, `NEW_IMAGE` for the item after the change, `OLD_IMAGE` for the item before it, or `NEW_AND_OLD_IMAGES`. Changing it replaces the stream, which gets another ARN. | <pre>object({<br/>    view_type = string<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the table. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Table ARN. |
| <a name="output_id"></a> [id](#output\_id) | Table ID, which is the table name. |
| <a name="output_name"></a> [name](#output\_name) | Table name. |
| <a name="output_stream_arn"></a> [stream\_arn](#output\_stream\_arn) | Stream ARN, or null when there is none. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- refactor(dynamodb-table): move o módulo para modules/aws/dynamodb-table<br><br>O endereço do módulo no Git e as tags não mudam.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(dynamodb-table)!: reconstrói a tabela, com chaves, capacidade e stream em objetos<br><br>O tipo de cada chave é declarado junto do nome dela, e a lista de atributos deixa de existir. A capacidade provisionada passa a receber as unidades de leitura e escrita, que antes não havia como informar.<br><br>Variáveis que mudaram:<br>- `hash_key`, `range_key` e `attributes`: `partition_key` e `sort_key`, com `name` e `type`<br>- `billing_mode`: `provisioned_capacity`, em que `null` é o pagamento por requisição<br>- `stream_enabled` e `stream_view_type`: `stream`<br><br>Os outputs passam a ser `name`, `arn`, `id` e `stream_arn`, que vale `null` sem stream. O módulo exige Terraform 1.15 e provider AWS 6.0.<br><br>Atualizar a partir da 0.x mantém a tabela, desde que o nome dela e as chaves não mudem.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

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