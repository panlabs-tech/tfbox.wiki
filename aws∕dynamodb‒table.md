# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_dynamodb_table" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/dynamodb-table/v0.1.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.4 |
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
| <a name="input_hash_key"></a> [hash\_key](#input\_hash\_key) | Nome de atributo a ser utilizado como chave primária (hash key) da tabela | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Nome da tabela a ser criada no DynamoDB | `string` | n/a | yes |
| <a name="input_attributes"></a> [attributes](#input\_attributes) | Informações sobre os atributos utilizados em index (hash e range key) da tabela no formato [{'name': 'field\_name', 'type': 'field\_type'}]. Todos os índices definidos para a tabela (hash key e range key) devem, obrigatoriamente, estarem contidos como elementos dessa lista de atributos. | `list(map(string))` | `[]` | no |
| <a name="input_billing_mode"></a> [billing\_mode](#input\_billing\_mode) | Tipo de cobrança associada ao consumo dos itens da tabela criada | `string` | `"PAY_PER_REQUEST"` | no |
| <a name="input_range_key"></a> [range\_key](#input\_range\_key) | Nome de atributo a ser utilizado como segunda parte da chave secundária (range key) da tabela | `string` | `null` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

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