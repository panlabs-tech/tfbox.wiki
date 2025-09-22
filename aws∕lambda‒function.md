# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_function" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-function/v0.7.0"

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
| <a name="provider_null"></a> [null](#provider\_null) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_event_rule.lambda_event_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) | resource |
| [aws_cloudwatch_event_target.lambda_event_target](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target) | resource |
| [aws_lambda_function.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_lambda_permission.eventbridge_invoke](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission) | resource |
| [null_resource.cleanup_lambda_package](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |
| [null_resource.zip_lambda_package](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_function_name"></a> [function\_name](#input\_function\_name) | Name of the Lambda function | `string` | n/a | yes |
| <a name="input_lambda_handler"></a> [lambda\_handler](#input\_lambda\_handler) | Lambda function handler (e.g., lambda\_function.lambda\_handler). | `string` | n/a | yes |
| <a name="input_role_arn"></a> [role\_arn](#input\_role\_arn) | IAM role ARN for Lambda execution | `string` | n/a | yes |
| <a name="input_runtime"></a> [runtime](#input\_runtime) | Lambda runtime (e.g., python3.13, nodejs22.x) | `string` | n/a | yes |
| <a name="input_source_code_path"></a> [source\_code\_path](#input\_source\_code\_path) | The local path where the Lambda source code is located (e.g 'app', 'app/src' or 'app/src/my\_app\_slice'). | `string` | n/a | yes |
| <a name="input_architectures"></a> [architectures](#input\_architectures) | Lambda code architecture (e.g., x86\_64, arm64) | `list(string)` | <pre>[<br/>  "x86_64"<br/>]</pre> | no |
| <a name="input_create_eventbridge_trigger"></a> [create\_eventbridge\_trigger](#input\_create\_eventbridge\_trigger) | Whether to create an EventBridge rule to trigger the Lambda function based on a cron expression. | `bool` | `false` | no |
| <a name="input_cron_expression"></a> [cron\_expression](#input\_cron\_expression) | Cron expression to schedule the Lambda function using EventBridge (e.g., cron(0 12 * * ? *)). | `string` | `""` | no |
| <a name="input_description"></a> [description](#input\_description) | Description of the Lambda function | `string` | `""` | no |
| <a name="input_environment_variables"></a> [environment\_variables](#input\_environment\_variables) | Map of environment variables to set for the Lambda function. | `map(string)` | `{}` | no |
| <a name="input_exclude_patterns"></a> [exclude\_patterns](#input\_exclude\_patterns) | List of glob patterns for files/directories to exclude from source code hash calculation. These files won't trigger Lambda redeployment when changed. | `list(string)` | <pre>[<br/>  "**/__pycache__/**",<br/>  "**/*.pyc",<br/>  "**/*.pyo",<br/>  "**/.git/**",<br/>  "**/.gitignore",<br/>  "**/.DS_Store",<br/>  "**/Thumbs.db",<br/>  "**/.vscode/**",<br/>  "**/.idea/**",<br/>  "**/README.md",<br/>  "**/readme.md",<br/>  "**/*.md",<br/>  "**/tests/**",<br/>  "**/test_*.py",<br/>  "**/*_test.py",<br/>  "**/docs/**",<br/>  "**/.pytest_cache/**",<br/>  "**/node_modules/**",<br/>  "**/.env*",<br/>  "**/tmp/**",<br/>  "**/temp/**"<br/>]</pre> | no |
| <a name="input_layers_arns"></a> [layers\_arns](#input\_layers\_arns) | List of ARNs for AWS managed Lambda Layers to attach to the function (e.g., AWS provided layers or layers from other accounts). | `list(string)` | `[]` | no |
| <a name="input_memory_size"></a> [memory\_size](#input\_memory\_size) | Function memory size in MB from 128 MB to 10240 MB (10 GB) | `number` | `128` | no |
| <a name="input_source_code_hash_enabled"></a> [source\_code\_hash\_enabled](#input\_source\_code\_hash\_enabled) | Whether to enable source code hash calculation for change detection. If false, will use timestamp-based triggers (always redeploy). | `bool` | `true` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to the Lambda function. | `map(string)` | `{}` | no |
| <a name="input_timeout"></a> [timeout](#input\_timeout) | Function timeout in seconds | `number` | `60` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_function_arn"></a> [function\_arn](#output\_function\_arn) | ARN of the Lambda function |
| <a name="output_function_name"></a> [function\_name](#output\_function\_name) | Name of the Lambda function |
| <a name="output_function_role_arn"></a> [function\_role\_arn](#output\_function\_role\_arn) | IAM role ARN used by the Lambda function |

<!-- END_TF_DOCS -->

# Changelog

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