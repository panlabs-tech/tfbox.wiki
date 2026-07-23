# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_iam_role" {
  source = "git::https://github.com/panlabs-tech/tfbox.git?ref=aws/iam-role/v0.3.0"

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
| [aws_iam_role.roles](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.policies_attachments](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [template_dir.policies_templates](https://registry.terraform.io/providers/hashicorp/template/latest/docs/resources/dir) | resource |
| [local_file.policies_files](https://registry.terraform.io/providers/hashicorp/local/latest/docs/data-sources/file) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_policies_template_config"></a> [policies\_template\_config](#input\_policies\_template\_config) | Configuration for IAM policy templates, including source and destination directories and template variables. | <pre>object(<br/>    {<br/>      templates_source_dir = string<br/>      templates_vars       = map(string)<br/>    }<br/>  )</pre> | n/a | yes |
| <a name="input_roles_config"></a> [roles\_config](#input\_roles\_config) | List of configuration maps for each IAM role that should be created in a single module call, including role name, trust policy file path and associated policy ARNs. | <pre>list(<br/>    object(<br/>      {<br/>        role_name             = string<br/>        trust_policy_filepath = string<br/>        policies_arns         = list(string)<br/>      }<br/>    )<br/>  )</pre> | n/a | yes |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the IAM role. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_policies_arns"></a> [policies\_arns](#output\_policies\_arns) | ARNs of the policies attached to the IAM roles. |
| <a name="output_roles_arns"></a> [roles\_arns](#output\_roles\_arns) | ARNs of the created IAM roles. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.3.0` (2025-09-10)

- [PR #30](https://github.com/ThiagoPanini/tfbox/pull/30) - pr(main): Improving the way users interact with iam_role module
- feat: improving way that policies and roles are created and enabling users to create multiple roles in a single module call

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