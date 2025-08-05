# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_function" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-function/v0.1.0"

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
| [aws_lambda_function.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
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
| <a name="input_cleanup_after_build"></a> [cleanup\_after\_build](#input\_cleanup\_after\_build) | Whether to cleanup the zip file after deployment. | `bool` | `true` | no |
| <a name="input_memory_size"></a> [memory\_size](#input\_memory\_size) | Function memory size in MB from 128 MB to 10240 MB (10 GB) | `number` | `128` | no |
| <a name="input_timeout"></a> [timeout](#input\_timeout) | Function timeout in seconds | `number` | `60` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_function_arn"></a> [function\_arn](#output\_function\_arn) | ARN of the Lambda function |
| <a name="output_function_name"></a> [function\_name](#output\_function\_name) | Name of the Lambda function |
| <a name="output_function_role_arn"></a> [function\_role\_arn](#output\_function\_role\_arn) | IAM role ARN used by the Lambda function |

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2025-08-05)

- [PR #24](https://github.com/ThiagoPanini/tfbox/pull/24) - pr(main): refs/heads/feature/improve-lambda-layer-logic -> main
- feat(LambdaFunction): first approach to zip and deploy lambda functions (wip)
- ci: adding steps for aws/sns-topic and aws/lambda-function modules