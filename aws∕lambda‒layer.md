# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_layer" {
  source = "git::https://github.com/panlabs-tech/tfbox.git?ref=aws/lambda-layer/v0.6.0"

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
| [aws_lambda_layer_version.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_layer_version) | resource |
| [null_resource.build_layer](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |
| [null_resource.cleanup_layer_build](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_layers_config"></a> [layers\_config](#input\_layers\_config) | A configuration object for the Lambda layers, including the mount point for building layers and whether to clean up temporary build directories after layer creation. | <pre>list(<br/>    object(<br/>      {<br/>        name                     = string<br/>        requirements             = list(string)<br/>        runtime                  = list(string)<br/>        description              = optional(string, "A lambda layer powered by tfbox")<br/>        compatible_architectures = optional(list(string), ["x86_64"])<br/>        license_info             = optional(string, null)<br/>      }<br/>    )<br/>  )</pre> | n/a | yes |
| <a name="input_layers_programming_language"></a> [layers\_programming\_language](#input\_layers\_programming\_language) | The programming language for the Lambda layers. Currently, only 'python' is supported. | `string` | `"python"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_layers_arns"></a> [layers\_arns](#output\_layers\_arns) | A map of Lambda layer ARNs created by this module, with layer names as keys. |

<!-- END_TF_DOCS -->

# Changelog

## `v0.6.0` (2025-09-17)

- [PR #32](https://github.com/ThiagoPanini/tfbox/pull/32) - pr(main): Adding source code hash on lambda-function and lambda-layer modules
- feat(aws/lambda-layer): adding a hash logic to the layers definition to ensure deployed layers are up to date
- feat(aws/lambda-layer): improving hash calculation and moving it to locals.tf

## `v0.5.0` (2025-09-10)

- [PR #31](https://github.com/ThiagoPanini/tfbox/pull/31) - pr(main): Refactoring aws/lambda-layer module
- feat: refactoring aws lambda layer module and improving the way users define layers

## `v0.4.0` (2025-08-10)

- [PR #25](https://github.com/ThiagoPanini/tfbox/pull/25) - pr(main): Improving aws/lambda-layer and aws/lambda-functio n modules
- feat(LambdaLayer): lambda-layer module improvement
- refactor(LambdaLayers): changing variable names

## `v0.3.0` (2025-08-05)

- [PR #24](https://github.com/ThiagoPanini/tfbox/pull/24) - pr(main): refs/heads/feature/improve-lambda-layer-logic -> main
- feat(aws/lambda-layer): refactoring zip package logic

## `v0.2.0` (2025-07-29)

- [PR #19](https://github.com/ThiagoPanini/tfbox/pull/19) - pr(main): Adding outputs and support for custom user tags
- feat: exposing outputs for each module and implementing user custom tags

## `v0.1.0` (2025-07-21)

- [PR #17](https://github.com/ThiagoPanini/tfbox/pull/17) - pr(main): Release SQS Queue Module v0.0.1
- feat(SQSQueue): starting the module development

## `v0.0.3` (2025-07-13)

- [PR #10](https://github.com/ThiagoPanini/tfbox/pull/10) - Docs improvement and lambda-layer module update
- docs(LambdaLayer): improving docs

## `v0.0.2` (2025-07-10)

- [PR #9](https://github.com/ThiagoPanini/tf-modules-showcase/pull/9) - Translate all Portuguese content to English across the repository
- Complete translation of all Terraform modules to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>

## `v0.0.1` (2025-07-10)

- [PR #7](https://github.com/ThiagoPanini/tf-modules-showcase/pull/7) - pr(main): refs/heads/feature/mvp-lambda-layer-module -> main
- chore: iniciando lógica de construção de módulo aws/lambda-layer
- chore: estabelecendo ToDos
- feat(LambdaLayer): first version launch