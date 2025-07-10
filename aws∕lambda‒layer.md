# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_layer" {
  source = "git::https://github.com/ThiagoPanini/tf-modules-showcase.git?ref=aws/lambda-layer/v0.0.1"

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
| <a name="input_compatible_runtimes"></a> [compatible\_runtimes](#input\_compatible\_runtimes) | Lista contendo todos os runtimes compatíveis para a versão do layer a ser criada | `list(string)` | n/a | yes |
| <a name="input_compatible_architectures"></a> [compatible\_architectures](#input\_compatible\_architectures) | Lista contendo todas as arquitetras compatíveis para a versão do layer Lambda a ser criada. | `list(string)` | <pre>[<br/>  "arm64",<br/>  "x86_64"<br/>]</pre> | no |
| <a name="input_flag_create_from_dir"></a> [flag\_create\_from\_dir](#input\_flag\_create\_from\_dir) | Flag para indicar se o(s) layer(s) será(ão) criado(s) através de arquivo(s) .zip disponibilizado(s) em um path específico passado pelo usuário. | `bool` | `true` | no |
| <a name="input_flag_create_from_input"></a> [flag\_create\_from\_input](#input\_flag\_create\_from\_input) | Flag para indicar se o(s) layer(s) será(ão) criado(s) através de um map (dicionário) passado pelo usuário contendo todas as informações do(s) layer(s). | `bool` | `false` | no |
| <a name="input_layers_input_params"></a> [layers\_input\_params](#input\_layers\_input\_params) | Lista de map(s) (dicionário) contendo as informações necessárias para criação dos layers. Este dicionário pode conter todo os parâmetros aceitos pelo resource aws\_lambda\_layer\_version (verificar documentação). O conteúdo desta variável é interpretado pelo módulo e utilizado como base para parametrização do resource aws\_lambda\_layer\_version. | `list(map(string))` | `[]` | no |
| <a name="input_layers_source_code_dir"></a> [layers\_source\_code\_dir](#input\_layers\_source\_code\_dir) | Diretório contendo todos os arquivos .zip a serem utilizados para a criação dos layers. | `string` | `""` | no |
| <a name="input_license_info"></a> [license\_info](#input\_license\_info) | Informações relacionadas a licença de software relacionada ao layer. Pode ser no formado de identificador SPDX (ex: MIT), uma URL que hospeda a licença (ex: https://opensource.org/licenses/MIT) ou então o texto completo da licença. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_condition"></a> [condition](#output\_condition) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2025-07-10)

- [PR #7](https://github.com/ThiagoPanini/tf-modules-showcase/pull/7) - pr(main): refs/heads/feature/mvp-lambda-layer-module -> main
- chore: iniciando lógica de construção de módulo aws/lambda-layer
- chore: estabelecendo ToDos
- feat(LambdaLayer): first version launch