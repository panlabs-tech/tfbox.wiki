# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_iam_role" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/iam-role/v0.1.0"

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
| <a name="provider_local"></a> [local](#provider\_local) | n/a |
| <a name="provider_template"></a> [template](#provider\_template) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.policies](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.existent_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.inline_attachments](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [template_dir.policies_templates](https://registry.terraform.io/providers/hashicorp/template/latest/docs/resources/dir) | resource |
| [local_file.policies_files](https://registry.terraform.io/providers/hashicorp/local/latest/docs/data-sources/file) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_policy_templates_source_dir"></a> [policy\_templates\_source\_dir](#input\_policy\_templates\_source\_dir) | Diretório de entrada contendo todos os templates definidos para criação das policies IAM. | `string` | n/a | yes |
| <a name="input_policy_templates_vars"></a> [policy\_templates\_vars](#input\_policy\_templates\_vars) | Variáveis e seus respectivos valores a serem substituídos nos templates de policies fornecidos. | `map(string)` | n/a | yes |
| <a name="input_role_name"></a> [role\_name](#input\_role\_name) | Nome da role IAM a ser criada. | `string` | n/a | yes |
| <a name="input_trust_policy_filepath"></a> [trust\_policy\_filepath](#input\_trust\_policy\_filepath) | Caminho para o arquivo JSON que define a trust policy a ser associada à role. | `string` | n/a | yes |
| <a name="input_existent_policy_arns"></a> [existent\_policy\_arns](#input\_existent\_policy\_arns) | ARNs de policies IAM já existentes a serem vinculadas na role criada através da chamada desde módulo. | `list(string)` | `[]` | no |
| <a name="input_policy_templates_destination_dir"></a> [policy\_templates\_destination\_dir](#input\_policy\_templates\_destination\_dir) | Diretório de saída a ser utilizado para armazenar todos os arquivos de templates já renderizados após a substituição das variáveis. Se não passado de forma explícita, o diretório de saída dos templates será criado automaticamente pelo módulo no mesmo nível do caminho definido em var.policies\_templates\_source\_dir | `string` | `""` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2025-03-04)

- [PR #6](https://github.com/ThiagoPanini/tf-modules-showcase/pull/6) - Habilitando a Criação de Roles IAM em aws/iam-roles
- chore: fixando versões do Terraform e do provider AWS
- faet: implementando lógica para criação de role e vínculo de policies IAM
- feat: ajustando nomes de variáveis para melhor representação das lógicas implementadas

## `v0.0.1` (2025-03-03)

- [PR #5](https://github.com/ThiagoPanini/tf-modules-showcase/pull/5) - MVP de Módulo para Criação de Roles e Policies IAM
- feat: finalizando lógica para criação de policies através de templates