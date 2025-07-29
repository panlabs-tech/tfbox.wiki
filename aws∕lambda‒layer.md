# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_layer" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-layer/v0.2.0"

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
| <a name="provider_archive"></a> [archive](#provider\_archive) | n/a |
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
| [archive_file.layer_zip](https://registry.terraform.io/providers/hashicorp/archive/latest/docs/data-sources/file) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_layers_info"></a> [layers\_info](#input\_layers\_info) | A layer configuration map holding the details for each layer to be created. Each key is the logical name of the layer, and the value is an object containing options such as Python requirements, runtime, description, and compatible architectures. | <pre>map(<br/>    object(<br/>      {<br/>        python_requirements      = list(string)<br/>        runtime                  = string<br/>        description              = optional(string, "A lambda layer created by Terraform module at git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-layer")<br/>        compatible_architectures = optional(list(string), ["x86_64"])<br/>        license_info             = optional(string, null)<br/>      }<br/>    )<br/>  )</pre> | n/a | yes |
| <a name="input_cleanup_after_build"></a> [cleanup\_after\_build](#input\_cleanup\_after\_build) | If true, the module will remove the temporary build directories after creating the Lambda layers. | `bool` | `true` | no |
| <a name="input_layers_mount_point"></a> [layers\_mount\_point](#input\_layers\_mount\_point) | The directory where layers will be built. This is a temporary directory used during the layer creation process. If this value is set to an empty string, the module will use a default path based on the root of the Terraform project. | `string` | `""` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_layer_arns"></a> [layer\_arns](#output\_layer\_arns) | ARNs of the created Lambda layers. |
| <a name="output_layer_names"></a> [layer\_names](#output\_layer\_names) | Names of the created Lambda layers. |
| <a name="output_layer_versions"></a> [layer\_versions](#output\_layer\_versions) | Version numbers of the created Lambda layers. |

<!-- END_TF_DOCS -->

# Changelog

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