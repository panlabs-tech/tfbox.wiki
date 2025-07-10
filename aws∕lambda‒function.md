# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_function" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/lambda-function/v0.0.2"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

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

## `v0.0.2` (2025-07-10)

- [PR #9](https://github.com/ThiagoPanini/tf-modules-showcase/pull/9) - Translate all Portuguese content to English across the repository
- Complete translation of all Terraform modules to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>

## `v0.0.1` (2025-07-10)

- [PR #7](https://github.com/ThiagoPanini/tf-modules-showcase/pull/7) - pr(main): refs/heads/feature/mvp-lambda-layer-module -> main
- chore: iniciando lógica de construção de módulo aws/lambda-layer