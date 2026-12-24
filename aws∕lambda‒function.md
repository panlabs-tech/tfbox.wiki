# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_function" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-function/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates a Lambda function from a local directory of code, with its log group
and, optionally, a schedule that invokes it.

Terraform packages the directory by itself, with no shell and no tool on the
machine. The package has what the directory has, so put the dependencies in it
beforehand, or deliver them in a layer. The function is only deployed again
when the content of the package differs from the code that is deployed. Every
file goes into the package readable and executable (mode 0755), whatever its
mode in the directory, so any machine builds the same package.

The package is built during the plan, inside the `.terraform` directory. To
apply a saved plan on another machine, take `.terraform` along with the plan.

The log group is `/aws/lambda/<name>`. If the function has already run without
this module, Lambda has created that log group: import it. The role needs
permission to write to it, but not to create it.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.15 |
| <a name="requirement_archive"></a> [archive](#requirement\_archive) | >= 2.5 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.27 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_archive"></a> [archive](#provider\_archive) | >= 2.5 |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.27 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_cloudwatch_event_rule.schedule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) | resource |
| [aws_cloudwatch_event_target.schedule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target) | resource |
| [aws_cloudwatch_log_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_lambda_function.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_lambda_permission.schedule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission) | resource |
| [archive_file.package](https://registry.terraform.io/providers/hashicorp/archive/latest/docs/data-sources/file) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_handler"></a> [handler](#input\_handler) | Entry point of the code, in the format of the runtime. In Python, `<file>.<function>`, such as `main.handler`. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Function name. | `string` | n/a | yes |
| <a name="input_role_arn"></a> [role\_arn](#input\_role\_arn) | ARN of the role the function runs with. It must exist and trust `lambda.amazonaws.com`. | `string` | n/a | yes |
| <a name="input_runtime"></a> [runtime](#input\_runtime) | Runtime identifier, such as `python3.14` or `nodejs24.x`. | `string` | n/a | yes |
| <a name="input_source_dir"></a> [source\_dir](#input\_source\_dir) | Path of the directory with the code of the function. Its content goes to the root of the package, so `handler` does not have the name of the directory. | `string` | n/a | yes |
| <a name="input_architectures"></a> [architectures](#input\_architectures) | Instruction set of the function, as a list with one item: `x86_64` or `arm64`. | `list(string)` | <pre>[<br/>  "x86_64"<br/>]</pre> | no |
| <a name="input_description"></a> [description](#input\_description) | Function description, of up to 256 characters. | `string` | `""` | no |
| <a name="input_environment_variables"></a> [environment\_variables](#input\_environment\_variables) | Environment variables of the function. Whoever can read the configuration of the function can read them. | `map(string)` | `{}` | no |
| <a name="input_exclude_patterns"></a> [exclude\_patterns](#input\_exclude\_patterns) | Glob patterns of the files to leave out of the package, relative to `source_dir`, such as `**/*.md`. A list given here replaces the default one, which only has what editors, git and Python leave behind, and `.env` files. | `list(string)` | <pre>[<br/>  "**/.env*",<br/>  "**/.git/**",<br/>  "**/.gitignore",<br/>  "**/.DS_Store",<br/>  "**/Thumbs.db",<br/>  "**/.idea/**",<br/>  "**/.vscode/**",<br/>  "**/__pycache__/**",<br/>  "**/*.pyc",<br/>  "**/*.pyo",<br/>  "**/.pytest_cache/**"<br/>]</pre> | no |
| <a name="input_layers"></a> [layers](#input\_layers) | ARNs of the layer versions the function uses, up to 5, in the order Lambda merges them. | `list(string)` | `[]` | no |
| <a name="input_log_retention_in_days"></a> [log\_retention\_in\_days](#input\_log\_retention\_in\_days) | Time CloudWatch keeps the logs of the function, in days: 1, 3, 5, 7, 14, 30, 60, 90, 120, 150, 180, 365, 400, 545, 731, 1096, 1827, 2192, 2557, 2922, 3288 or 3653. Set to 0 to keep them forever. | `number` | `30` | no |
| <a name="input_memory_size"></a> [memory\_size](#input\_memory\_size) | Memory of the function, from 128 to 10240 MB (10 GB). CPU grows with it. | `number` | `128` | no |
| <a name="input_schedule"></a> [schedule](#input\_schedule) | Schedule on which EventBridge invokes the function, or null to have none.<br/><br/>- `expression`: `cron(...)`, in UTC, or `rate(...)`, such as `cron(0 12 * * ? *)` or `rate(5 minutes)`. | <pre>object({<br/>    expression = string<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the function, of its log group and of its schedule. | `map(string)` | `{}` | no |
| <a name="input_timeout"></a> [timeout](#input\_timeout) | Time the function may run, from 1 to 900 seconds (15 minutes). | `number` | `60` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Function ARN. |
| <a name="output_name"></a> [name](#output\_name) | Function name. |
| <a name="output_role_arn"></a> [role\_arn](#output\_role\_arn) | ARN of the role the function runs with. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- refactor(lambda-function): move o módulo para modules/aws/lambda-function<br><br>O endereço do módulo no Git e as tags não mudam.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(lambda-function)!: reconstrói a função, empacotada pelo Terraform e com log que expira<br><br>O pacote é montado durante o plan, sem shell nem `zip` na máquina, e a função só é reimplantada quando o conteúdo do pacote difere do código implantado. O módulo passa a criar o grupo de logs, que guarda os logs por 30 dias.<br><br>Variáveis que mudaram:<br>- `function_name`: `name`<br>- `source_code_path`: `source_dir`<br>- `lambda_handler`: `handler`, que aceita o formato de qualquer runtime. O conteúdo do diretório agora fica na raiz do pacote, então o handler perde o nome do diretório<br>- `layers_arns`: `layers`<br>- `create_eventbridge_trigger` e `cron_expression`: `schedule`, que também aceita `rate(...)`<br>- `exclude_patterns` agora tira os arquivos do pacote, e não só do hash. A lista padrão ficou menor, para não tirar de uma dependência o que ela usa, como `docs` e `tests`<br>- `source_code_hash_enabled` deixa de existir<br><br>Variável nova: `log_retention_in_days`.<br><br>Os outputs são `name`, `arn` e `role_arn`. O módulo exige Terraform 1.15, provider AWS 6.27 e provider archive 2.5.<br><br>Atualizar a partir da 0.x mantém a função e recria o agendamento, cuja regra passa a se chamar `<nome>-trigger`. Se a função já rodou, importe o grupo de logs `/aws/lambda/<nome>`, que a Lambda criou.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- fix(lambda-function): confere o número de layers<br><br>O plan recusa mais de 5 layers, o limite da Lambda, e a mensagem de `log_retention_in_days` lista todos os valores aceitos.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

## `v0.7.0` (2025-09-22)

- [PR #33](https://github.com/ThiagoPanini/tfbox/pull/33) - pr(main): Including a description parameter on lambda function module
- feat(aws/lambda-function): adding a description paramter to lambda function  module

## `v0.6.0` (2025-09-17)

- [PR #32](https://github.com/ThiagoPanini/tfbox/pull/32) - pr(main): Adding source code hash on lambda-function and lambda-layer modules
- feat(aws/lambda-function): adding source code hash to track application changes and force lambda redeployments

## `v0.5.0` (2025-09-10)

- [PR #31](https://github.com/ThiagoPanini/tfbox/pull/31) - pr(main): Refactoring aws/lambda-layer module
- feat: refactoring aws lambda layer module and improving the way users define layers

## `v0.4.0` (2025-09-08)

- [PR #28](https://github.com/ThiagoPanini/tfbox/pull/28) - pr(main): Improving lambda layer creation and attachment on aws/lambda-function module
- feat(aws/lambda-function): adding support for aws managed lambda layers

## `v0.3.1` (2025-08-10)

- [PR #27](https://github.com/ThiagoPanini/tfbox/pull/27) - pr(main): Fixing aws/lambda-function module when `source_code_path` is two or more levels above
- fix(aws/lambda-function): adding support for source package path in upper levels

## `v0.3.0` (2025-08-10)

- [PR #26](https://github.com/ThiagoPanini/tfbox/pull/26) - pr(main): Release aws/lambda-function module v0.3.0
- feat(aws/lambda-function): updating call for aws/lambda-layer module for v0.4.0
- chore(aws/lambda-function): removing ToDos comment

## `v0.2.0` (2025-08-10)

- [PR #25](https://github.com/ThiagoPanini/tfbox/pull/25) - pr(main): Improving aws/lambda-layer and aws/lambda-functio n modules
- feat(LambdaFunction): working on layers feature
- feat(aws/lambda-function): improving module's logic
- feat(aws/lambda-function): adding eventbridge trigger support
- feat(aws/lambda-function): updating call for aws/lambda-layer module for v0.3.0
- feat(aws/lambda-function): updating call for aws/lambda-layer module for v0.4.0
- feat(aws/lambda-function): temporary calling aws/lambda-layer module from local source

## `v0.1.0` (2025-08-05)

- [PR #24](https://github.com/ThiagoPanini/tfbox/pull/24) - pr(main): refs/heads/feature/improve-lambda-layer-logic -> main
- feat(LambdaFunction): first approach to zip and deploy lambda functions (wip)
- ci: adding steps for aws/sns-topic and aws/lambda-function modules

## `v0.0.1` (2025-08-05)

- [PR #23](https://github.com/ThiagoPanini/tfbox/pull/23) - WIP: Launch of aws/lambda-function module
- feat(LambdaFunction): first approach to zip and deploy lambda functions (wip)
- ci: adding steps for aws/sns-topic and aws/lambda-function modules