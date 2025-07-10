# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_layer" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/lambda-layer/v0.0.2"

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

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_lambda_layer_version.from_dir](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_layer_version) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_compatible_runtimes"></a> [compatible\_runtimes](#input\_compatible\_runtimes) | List containing all compatible runtimes for the layer version to be created | `list(string)` | n/a | yes |
| <a name="input_compatible_architectures"></a> [compatible\_architectures](#input\_compatible\_architectures) | List containing all compatible architectures for the Lambda layer version to be created. | `list(string)` | <pre>[<br/>  "arm64",<br/>  "x86_64"<br/>]</pre> | no |
| <a name="input_flag_create_from_dir"></a> [flag\_create\_from\_dir](#input\_flag\_create\_from\_dir) | Flag to indicate if the layer(s) will be created through .zip file(s) available in a specific path provided by the user. | `bool` | `true` | no |
| <a name="input_flag_create_from_input"></a> [flag\_create\_from\_input](#input\_flag\_create\_from\_input) | Flag to indicate if the layer(s) will be created through a map (dictionary) passed by the user containing all information of the layer(s). | `bool` | `false` | no |
| <a name="input_layers_input_params"></a> [layers\_input\_params](#input\_layers\_input\_params) | List of map(s) (dictionary) containing the necessary information for creating layers. This dictionary can contain all parameters accepted by the aws\_lambda\_layer\_version resource (check documentation). The content of this variable is interpreted by the module and used as basis for parameterization of the aws\_lambda\_layer\_version resource. | `list(map(string))` | `[]` | no |
| <a name="input_layers_source_code_dir"></a> [layers\_source\_code\_dir](#input\_layers\_source\_code\_dir) | Directory containing all .zip files to be used for creating layers. | `string` | `""` | no |
| <a name="input_license_info"></a> [license\_info](#input\_license\_info) | Information related to software license related to the layer. Can be in SPDX identifier format (e.g.: MIT), a URL hosting the license (e.g.: https://opensource.org/licenses/MIT) or the full text of the license. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_condition"></a> [condition](#output\_condition) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.2` (2025-07-10)

- [PR #9](https://github.com/ThiagoPanini/tf-modules-showcase/pull/9) - Translate all Portuguese content to English across the repository
- Complete translation of all Terraform modules to English<br><br>Co-authored-by: ThiagoPanini <38161178+ThiagoPanini@users.noreply.github.com>

## `v0.0.1` (2025-07-10)

- [PR #7](https://github.com/ThiagoPanini/tf-modules-showcase/pull/7) - pr(main): refs/heads/feature/mvp-lambda-layer-module -> main
- chore: iniciando lógica de construção de módulo aws/lambda-layer
- chore: estabelecendo ToDos
- feat(LambdaLayer): first version launch