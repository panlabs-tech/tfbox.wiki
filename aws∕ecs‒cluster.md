# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_ecs_cluster" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/ecs-cluster/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates an ECS cluster, associates capacity providers that already exist with
it and sets its default capacity provider strategy: where a service runs when
it has neither a launch type nor a strategy of its own. By default, that is
`FARGATE`. The module creates no service, role, network or EC2 capacity.

The association is authoritative: the next apply removes any capacity provider
associated with the cluster outside the module. The outputs wait for the
association, so a service that uses them is only created once the cluster has
its default strategy.

Container Insights is off, because AWS charges for its metrics. Set
`container_insights` to turn it on. According to the AWS documentation, a
cluster deleted without it and created again with the same name does not get it
at creation, unless 7 days have passed.

The first cluster of an account requires, from whoever applies, the
`iam:CreateServiceLinkedRole` permission for `ecs.amazonaws.com`.

ECS raises no error when the name already exists in the account and region: the
module adopts the existing cluster, and a destroy deletes it.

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
| [aws_ecs_cluster.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_cluster) | resource |
| [aws_ecs_cluster_capacity_providers.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_cluster_capacity_providers) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Cluster name, with up to 255 letters, digits, hyphens and underscores. | `string` | n/a | yes |
| <a name="input_capacity_providers"></a> [capacity\_providers](#input\_capacity\_providers) | Names of the capacity providers associated with the cluster: `FARGATE`, `FARGATE_SPOT` or any other that already exists in the account.<br/><br/>The given list replaces the whole default. Change `default_capacity_provider_strategy` along with it, because the strategy only accepts providers from this list. To associate none, set both to `[]`. | `list(string)` | <pre>[<br/>  "FARGATE",<br/>  "FARGATE_SPOT"<br/>]</pre> | no |
| <a name="input_container_insights"></a> [container\_insights](#input\_container\_insights) | Container Insights mode: `disabled`, `enabled`, or `enhanced` for enhanced observability. AWS charges for the metrics it collects. | `string` | `"disabled"` | no |
| <a name="input_default_capacity_provider_strategy"></a> [default\_capacity\_provider\_strategy](#input\_default\_capacity\_provider\_strategy) | Where a service runs when it has neither a launch type nor a strategy of its own. The tasks are split between the items, and each provider appears only once.<br/><br/>- `capacity_provider`: name of a provider from `capacity_providers`. ECS does not accept Fargate and EC2 providers in the same strategy.<br/>- `base`: minimum number of tasks that run on this provider, from 0 to 100000. Only one item may have a base above 0. Defaults to 0.<br/>- `weight`: share of the remaining tasks that run on this provider, relative to the other items, from 0 to 1000. Defaults to 1. With more than one item, a provider of weight 0 gets no tasks, and ECS refuses to create the service if every weight is 0. | <pre>list(object({<br/>    capacity_provider = string<br/>    base              = optional(number, 0)<br/>    weight            = optional(number, 1)<br/>  }))</pre> | <pre>[<br/>  {<br/>    "capacity_provider": "FARGATE"<br/>  }<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the cluster. The association of capacity providers does not take tags. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Cluster ARN, given only after the capacity providers are associated. |
| <a name="output_name"></a> [name](#output\_name) | Cluster name, given only after the capacity providers are associated. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-24)

- :twisted_rightwards_arrows:**[PR #164](https://github.com/ThiagoPanini/tfbox/pull/164)** - feat: acrescenta o módulo ecs-cluster, com o papel de teste e a limpeza que o provam
- feat(ecs-cluster): cria o cluster ECS, com capacity providers associados e estratégia padrão<br><br>Só com o nome, o cluster sai com `FARGATE` e `FARGATE_SPOT` associados, e um serviço que não diz onde roda vai para o `FARGATE`. O módulo cria apenas o cluster e a associação: serviços, roles, rede, load balancer e capacidade EC2 ficam fora, cada um com o próprio ciclo de vida.<br><br>Variáveis:<br>- `name`: o nome do cluster, repassado sem transformação<br>- `container_insights`: `disabled` por padrão, `enabled` ou `enhanced`<br>- `capacity_providers`: os providers associados, inclusive um de EC2 que já exista na conta<br>- `default_capacity_provider_strategy`: como dividir as tasks entre eles, com `base` e `weight`<br>- `tags`<br><br>Os outputs são `name` e `arn`, entregues só depois da associação, para que um serviço criado no mesmo apply já encontre a estratégia padrão. O módulo exige Terraform 1.15 e provider AWS 6.0.<br><br>Antes de usar:<br>- A associação é autoritativa: um provider associado por fora sai do cluster no apply seguinte.<br>- O primeiro cluster de uma conta exige, de quem aplica, a permissão `iam:CreateServiceLinkedRole` para `ecs.amazonaws.com`.<br>- Um nome que já existe na conta e na região não dá erro: o módulo adota o cluster, e o `destroy` o apaga.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#164 -->