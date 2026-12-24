# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_iam_role" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/iam-role/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates an IAM role with its trust policy, creates its policies from a
directory of templates and attaches them, along with existing policies.

The role has only the permissions it is given. Review the wildcards in the
templates, because scanners such as Trivy do not read these files.

The templates belong to the caller, use the syntax of `templatefile` and are
rendered in memory, without writing any file. A template that refers to a
variable that was not given fails the plan. It may name the role itself,
through the `arn` output of this module.

Destroying the role also detaches the policies attached to it outside of this
module.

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
| [aws_iam_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.existing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Role name. The name of every policy created from a template starts with it. | `string` | n/a | yes |
| <a name="input_trust_policy"></a> [trust\_policy](#input\_trust\_policy) | Trust policy: the JSON document that says who may assume the role. To keep it in a file, pass `file("${path.module}/trust-policy.json")`. | `string` | n/a | yes |
| <a name="input_existing_policy_arns"></a> [existing\_policy\_arns](#input\_existing\_policy\_arns) | ARNs of existing policies to attach to the role, each under a key of your choice. Only the keys must be known before the apply, so a policy created in the same configuration is accepted. | `map(string)` | `{}` | no |
| <a name="input_permissions_boundary_arn"></a> [permissions\_boundary\_arn](#input\_permissions\_boundary\_arn) | ARN of the policy that limits the permissions the role can have, or null for no permissions boundary. | `string` | `null` | no |
| <a name="input_policy_templates"></a> [policy\_templates](#input\_policy\_templates) | Policies created from templates and attached to the role, or null to create none. Each `.json`, `.tpl` or `.json.tpl` file in the directory becomes a policy named `<role>-<file>`, without the extension.<br/><br/>- `directory`: path of the directory, which should start with `${path.module}`. A relative path starts where Terraform runs, never in this module. Subdirectories and files with other extensions are ignored.<br/>- `variables`: values of the variables of all templates. An IAM policy variable, such as `${aws:username}`, is written `$${aws:username}` in the template. | <pre>object({<br/>    directory = string<br/>    variables = optional(map(string), {})<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the role and of the policies created from templates. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Role ARN. |
| <a name="output_name"></a> [name](#output\_name) | Role name. |
| <a name="output_policy_arns"></a> [policy\_arns](#output\_policy\_arns) | ARNs of the policies created from the templates, by template name. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- refactor(iam-role): move o módulo para modules/aws/iam-role<br><br>O endereço do módulo no Git e as tags não mudam.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(iam-role)!: reconstrói a role, uma por chamada e com políticas renderizadas em memória<br><br>Cada chamada cria uma role. As políticas são renderizadas em memória a partir dos templates: o módulo não grava mais arquivos no diretório de quem chama nem usa os providers `template` e `local`. A role aceita um permissions boundary, e as tags passam a valer também para as políticas criadas.<br><br>O plan falha se um template libera todas as ações de um serviço em todos os recursos, ou se a política de confiança aceita qualquer principal sem uma condição. Uma role que precise de tanto recebe uma política existente, por ARN.<br><br>Variáveis que mudaram:<br>- `roles_config`: `name`, `trust_policy` e `existing_policy_arns`, um mapa em que a chave identifica a política. Para várias roles, use `for_each` no bloco `module`<br>- `trust_policy_filepath`: `trust_policy`, que recebe o documento, e não o caminho do arquivo<br>- `policies_template_config`: `policy_templates`, com `directory` e `variables`<br><br>Cada política criada se chama `<role>-<template>` e é anexada à role sem precisar informar o ARN.<br><br>Os outputs são `name`, `arn` e `policy_arns`. O módulo exige Terraform 1.15 e provider AWS 6.0.<br><br>Atualizar a partir da 0.x recria as roles e as políticas, porque os endereços dos recursos e os nomes das políticas mudaram.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- fix(iam-role): aceita qualquer política e confere o tamanho do nome das que cria<br><br>A recusa anunciada em "reconstrói a role, uma por chamada e com políticas renderizadas em memória" deixou de existir e não faz parte deste release. O plan não falha mais por causa de um template que libera todas as ações de um serviço em todos os recursos, nem de uma política de confiança que aceita qualquer principal. Revise os curingas dos templates: ferramentas como o Trivy não leem esses arquivos.<br><br>O plan passa a recusar o template cujo nome faria a política, `<role>-<template>`, passar dos 128 caracteres que o IAM aceita.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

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