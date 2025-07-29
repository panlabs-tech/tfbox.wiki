# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_iam_role" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/iam-role/v0.2.0"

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
| <a name="input_policy_templates_source_dir"></a> [policy\_templates\_source\_dir](#input\_policy\_templates\_source\_dir) | Input directory containing all templates defined for creating IAM policies. | `string` | n/a | yes |
| <a name="input_policy_templates_vars"></a> [policy\_templates\_vars](#input\_policy\_templates\_vars) | Variables and their respective values to be substituted in the provided policy templates. | `map(string)` | n/a | yes |
| <a name="input_role_name"></a> [role\_name](#input\_role\_name) | Name of the IAM role to be created. | `string` | n/a | yes |
| <a name="input_trust_policy_filepath"></a> [trust\_policy\_filepath](#input\_trust\_policy\_filepath) | Path to the JSON file that defines the trust policy to be associated with the role. | `string` | n/a | yes |
| <a name="input_existent_policy_arns"></a> [existent\_policy\_arns](#input\_existent\_policy\_arns) | ARNs of existing IAM policies to be linked in the role created through this module call. | `list(string)` | `[]` | no |
| <a name="input_policy_templates_destination_dir"></a> [policy\_templates\_destination\_dir](#input\_policy\_templates\_destination\_dir) | Output directory to be used to store all template files already rendered after variable substitution. If not passed explicitly, the template output directory will be automatically created by the module at the same level as the path defined in var.policies\_templates\_source\_dir | `string` | `""` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the IAM role. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_attached_policy_arns"></a> [attached\_policy\_arns](#output\_attached\_policy\_arns) | List of ARNs for policies attached to the IAM role. |
| <a name="output_role_arn"></a> [role\_arn](#output\_role\_arn) | ARN of the IAM role. |
| <a name="output_role_name"></a> [role\_name](#output\_role\_name) | Name of the IAM role. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.2.0` (2025-07-29)

- [PR #19](https://github.com/ThiagoPanini/tfbox/pull/19) - pr(main): Adding outputs and support for custom user tags
- feat: exposing outputs for each module and implementing user custom tags

## `v0.1.1` (2025-07-10)

- [PR #9](https://github.com/ThiagoPanini/tf-modules-showcase/pull/9) - Translate all Portuguese content to English across the repository
- Complete translation of all Terraform modules to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>

## `v0.1.0` (2025-03-04)

- [PR #6](https://github.com/ThiagoPanini/tf-modules-showcase/pull/6) - Habilitando a Criação de Roles IAM em aws/iam-roles
- chore: fixando versões do Terraform e do provider AWS
- faet: implementando lógica para criação de role e vínculo de policies IAM
- feat: ajustando nomes de variáveis para melhor representação das lógicas implementadas

## `v0.0.1` (2025-03-03)

- [PR #5](https://github.com/ThiagoPanini/tf-modules-showcase/pull/5) - MVP de Módulo para Criação de Roles e Policies IAM
- feat: finalizando lógica para criação de policies através de templates