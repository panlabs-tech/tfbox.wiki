# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_lambda_layer" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/lambda-layer/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Builds a Lambda layer from a list of Python requirements and publishes it.

The machine that runs `terraform apply` needs `python3`, 3.9 or later, with
pip and access to its package index. Its Python version and its architecture
do not have to be the ones of the layer: each runtime gets its own copy of the
packages, made for it. Nothing is compiled, so every package must be available
as a wheel, and a layer for both architectures only accepts packages without
compiled code. If the machine does not run Linux, what a package only requires
on Linux is left out.

The artifact is written to `.terraform/tfbox-lambda-layer`, in the directory of
the root module, and is only read to publish the layer. A plan does not need
it.

The layer is built and published again only when one of its variables changes.
A new release of a package is not a change, so pin the versions. The new
version of the layer is published before the previous one is deleted.

To build again without a change, replace the artifact, with the option
`-replace='module.<name>.terraform_data.artifact'`. Do the same if Terraform
built the layer, failed to publish it and now runs on another machine, which
does not have the artifact.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.15 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.0 |
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_lambda_layer_version.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_layer_version) | resource |
| [terraform_data.artifact](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_compatible_runtimes"></a> [compatible\_runtimes](#input\_compatible\_runtimes) | Python runtimes that can use the layer, such as `python3.13`. Each one gets its own copy of the packages. | `set(string)` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Layer name. | `string` | n/a | yes |
| <a name="input_requirements"></a> [requirements](#input\_requirements) | Python packages of the layer, each one as a line of a pip requirements file, such as `requests==2.32.5`. | `set(string)` | n/a | yes |
| <a name="input_compatible_architectures"></a> [compatible\_architectures](#input\_compatible\_architectures) | Architectures that can use the layer: `x86_64`, `arm64` or, if no package has compiled code, both. | `set(string)` | <pre>[<br/>  "x86_64"<br/>]</pre> | no |
| <a name="input_description"></a> [description](#input\_description) | Description of the layer version, with up to 256 characters. | `string` | `""` | no |
| <a name="input_license_info"></a> [license\_info](#input\_license\_info) | License of the layer: an SPDX identifier, a URL or the full text, with up to 512 characters. | `string` | `""` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | ARN of the layer version, which is what a Lambda function takes. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/ThiagoPanini/tfbox/pull/156)** - feat: reconstrói o tfbox como biblioteca de módulos com entrega por agentes
- refactor(lambda-layer): move o módulo para modules/aws/lambda-layer<br><br>O endereço do módulo no Git e as tags não mudam.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(lambda-layer)!: reconstrói a layer, uma por chamada e instalada para cada runtime<br><br>O módulo publica uma layer por chamada. Para várias, use `for_each` no bloco `module`.<br><br>Os pacotes são instalados para cada runtime e para a arquitetura da layer, e não mais para o Python da máquina que roda o Terraform. Só são aceitos pacotes disponíveis como wheel, porque nada é compilado. A máquina precisa de Python 3.9 com pip, e não mais de `bash` e `zip`.<br><br>Sem mudança nas variáveis, um novo apply não publica nada, e o plan sai vazio mesmo numa máquina sem o artefato, que fica em `.terraform/tfbox-lambda-layer`.<br><br>Variáveis que mudaram:<br>- `layers_config`: `name`, `requirements`, `compatible_runtimes`, `compatible_architectures`, `description` e `license_info`<br>- `layers_programming_language`: retirada, porque só havia Python<br><br>O output `layers_arns` dá lugar a `arn`, o ARN da versão publicada. O módulo exige Terraform 1.15 e provider AWS 6.0.<br><br>Atualizar a partir da 0.x recria as layers, porque os endereços dos recursos mudaram.<br><br>O código passa para modules/aws/lambda-layer. O endereço do módulo no Git não muda.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- fix(lambda-layer): deixa `description` e `license_info` vazias por padrão<br><br>Como nos outros módulos, o texto que não é informado vale `""`, e não `null`. A layer publicada é a mesma, e quem repassa `null` continua sem descrição e sem licença.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#156 -->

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