# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_iam_role" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/iam-role/v0.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |
| <a name="provider_local"></a> [local](#provider\_local) | n/a |
| <a name="provider_template"></a> [template](#provider\_template) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.policies](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [template_dir.policies_templates](https://registry.terraform.io/providers/hashicorp/template/latest/docs/resources/dir) | resource |
| [local_file.policies_files](https://registry.terraform.io/providers/hashicorp/local/latest/docs/data-sources/file) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_policies_templates_source_dir"></a> [policies\_templates\_source\_dir](#input\_policies\_templates\_source\_dir) | Diretório de entrada contendo todos os templates definidos para criação das policies IAM. | `string` | n/a | yes |
| <a name="input_policies_templates_vars"></a> [policies\_templates\_vars](#input\_policies\_templates\_vars) | Variáveis e seus respectivos valores a serem substituídos nos templates de policies fornecidos. | `map(string)` | n/a | yes |
| <a name="input_policies_templates_destination_dir"></a> [policies\_templates\_destination\_dir](#input\_policies\_templates\_destination\_dir) | Diretório de saída a ser utilizado para armazenar todos os arquivos de templates já renderizados após a substituição das variáveis. Se não passado de forma explícita, o diretório de saída dos templates será criado automaticamente pelo módulo no mesmo nível do caminho definido em var.policies\_templates\_source\_dir | `string` | `""` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2025-03-03)

- [PR #5](https://github.com/ThiagoPanini/tf-modules-showcase/pull/5) - MVP de Módulo para Criação de Roles e Policies IAM
- feat: finalizando lógica para criação de policies através de templates