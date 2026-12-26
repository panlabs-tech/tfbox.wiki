# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_load_balancer" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/load-balancer/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
Creates an Application or a Network Load Balancer, for several services to share. It
is internal, protected against deletion and always in a security group.
`security_group` creates one for this load balancer alone, with the rules you write
and no other: until one lets the clients in, nobody gets in.

An Application Load Balancer comes with its listeners, which answer 404, with no
body, to a request that no service takes. `https` creates the HTTPS listener from the
ARN of a certificate, with the security policy that AWS recommends. `http` creates
the one for plain HTTP, which only sends the client to HTTPS, unless it is told to
serve. Without `http`, nothing listens on port 80.

A Network Load Balancer listens on no port until a service brings its own, because
each port serves a single service. Its addresses can be fixed, with `addresses`.

The module creates no target group and no listener rule: each service brings its
own, so a new service changes nothing here. The `ecs-service` module creates them
when it receives the ARN of the listener. This is the whole declaration of a
cluster, an Application Load Balancer and a service:

```hcl
module "cluster" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/ecs-cluster/vX.Y.Z"

  name = "main"
}

module "load_balancer" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/load-balancer/vX.Y.Z"

  name       = "main"
  type       = "application"
  subnet_ids = var.subnet_ids
  https      = { certificate_arn = var.certificate_arn }

  # Who may connect to the load balancer.
  security_group = {
    vpc_id = var.vpc_id
    ingress_rules = {
      clients = { ip_protocol = "tcp", from_port = 443, to_port = 443, cidr_ipv4 = "10.0.0.0/8" }
    }
  }
}

module "orders" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/ecs-service/vX.Y.Z"

  name               = "orders"
  cluster_arn        = module.cluster.arn
  subnet_ids         = var.subnet_ids
  execution_role_arn = var.execution_role_arn
  image              = "123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:1.4.0"
  port               = 8080

  # Lets the tasks out to the image and to the logs.
  security_group = {
    vpc_id = var.vpc_id
    egress_rules = {
      https = { ip_protocol = "tcp", from_port = 443, to_port = 443, cidr_ipv4 = "0.0.0.0/0" }
    }
  }

  load_balancer = {
    rule           = { listener_arn = module.load_balancer.https_listener_arn, hosts = ["orders.example.com"] }
    security_group = { id = module.load_balancer.security_group_id }
  }
}
```

Behind a Network Load Balancer, the service receives the ARN of the load balancer and
creates its own listener, on the port you choose:

```hcl
load_balancer = {
  listener       = { load_balancer_arn = module.load_balancer.arn, port = 5432 }
  security_group = { id = module.load_balancer.security_group_id }
}
```

With `load_balancer.security_group`, the service writes the rules that let the
traffic go from the load balancer to its tasks. The rule that lets the clients in
to the load balancer is yours, in `security_group` or in a group that you give it.

Changing `name`, `type` or `internal` recreates the load balancer, with another DNS
name. So does taking a subnet out of a Network Load Balancer, or changing one of its
fixed addresses. When services of the same configuration use the load balancer,
Terraform creates the new one before it deletes the old one, and AWS refuses two with
the same name: change `name` along with whatever recreates it.

With the protection on, AWS refuses to delete the load balancer, and so to recreate
it. The refusal only comes after Terraform has deleted the listeners and, with a new
name or a destroy, the rules of the created security group. To do it on purpose takes
two steps: apply with `deletion_protection = false`, and only then make the change or
run the destroy. After a refusal, turn the protection off in AWS and repeat the
command.

With `logs`, the load balancer writes its logs to a bucket of yours. The module creates
neither the bucket nor its policy: `examples/complete` has a policy for each type.

Trivy reports two options that have to be asked for: plain HTTP without the
redirect, as `AWS-0054`, and `internal = false`, as `AWS-0053`. If you scan your
code with it, accept each one with an ignore comment for that ID, on the line above
the `module` block. It is valid for that call alone.

The module creates neither a certificate nor a domain record: both come from
outside. The outputs `dns_name` and `zone_id` are what an alias record needs.

The first load balancer of an account requires, from whoever applies, the
`iam:CreateServiceLinkedRole` permission for `elasticloadbalancing.amazonaws.com`.

## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.15 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.33 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.33 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_lb.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) | resource |
| [aws_lb_listener.http](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_lb_listener.https](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) | resource |
| [aws_security_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_vpc_security_group_egress_rule.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_egress_rule) | resource |
| [aws_vpc_security_group_ingress_rule.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_ingress_rule) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_name"></a> [name](#input\_name) | Name of the load balancer and of the security group that `security_group` creates, with up to 32 letters, digits and hyphens. It must be unique in the account and region. Changing it recreates the load balancer, with another DNS name. | `string` | n/a | yes |
| <a name="input_subnet_ids"></a> [subnet\_ids](#input\_subnet\_ids) | IDs of the subnets of the load balancer, each in a different availability zone: at least two for an Application Load Balancer, and at least one for a Network one. They must cover the zones of the subnets of the services: a task in a zone that the load balancer does not have never becomes healthy.<br/><br/>A Network Load Balancer takes a new subnet in place, but taking one out, or exchanging it for another, recreates the load balancer, with another DNS name. Change `name` in the same apply. With the old name, Terraform plans the exchange as an update, which AWS refuses. And when services of the same configuration use the load balancer, the new one is created before the old one is deleted. | `list(string)` | n/a | yes |
| <a name="input_type"></a> [type](#input\_type) | Type of the load balancer: `application`, for HTTP and HTTPS, or `network`, for TCP and TLS. Changing it recreates the load balancer, with another DNS name. When services of the same configuration use the load balancer, change `name` too, because the new one is created before the old one is deleted. | `string` | n/a | yes |
| <a name="input_addresses"></a> [addresses](#input\_addresses) | Fixed addresses of a Network Load Balancer, for clients that only allow known addresses. The key is the ID of a subnet of `subnet_ids`. A subnet that is left out gets an address that AWS picks. Defaults to none.<br/><br/>An address goes in along with its subnet. Giving, changing or taking out the address of a subnet that the load balancer already has recreates the load balancer, with another DNS name. Change `name` in the same apply, because with the old name Terraform plans an update, which AWS refuses.<br/><br/>When services of the same configuration use the load balancer, whatever recreates it must also change every address, because the new one is created before the old one gives them back.<br/><br/>Each item has exactly one of the two attributes:<br/><br/>- `allocation_id`: allocation ID of an Elastic IP, for a load balancer with `internal = false`.<br/>- `private_ipv4_address`: free address of the subnet, for an internal load balancer. AWS keeps for itself the first four addresses of every subnet, and the last one. | <pre>map(object({<br/>    allocation_id        = optional(string)<br/>    private_ipv4_address = optional(string)<br/>  }))</pre> | `{}` | no |
| <a name="input_cross_zone"></a> [cross\_zone](#input\_cross\_zone) | Whether the address of a Network Load Balancer in each zone sends connections to the tasks of every zone, or null for true. With false, it only sends them to the tasks of its own zone, which saves the charge for data between zones, and a zone without a healthy task takes no connection. An Application Load Balancer always reaches every zone. | `bool` | `null` | no |
| <a name="input_deletion_protection"></a> [deletion\_protection](#input\_deletion\_protection) | Whether AWS refuses to delete the load balancer, and so to recreate it. To do either on purpose, first apply with false. | `bool` | `true` | no |
| <a name="input_http"></a> [http](#input\_http) | HTTP listener of an Application Load Balancer, or null for nothing to take plain HTTP. An Application Load Balancer must have `https`, `http` or both.<br/><br/>- `port`: port the listener takes requests on. Defaults to 80.<br/>- `redirect_to_https`: whether the listener only sends the client to the port of `https`, so that the rules of the services go in the HTTPS listener. Defaults to true, so that plain HTTP, which anyone on the way can read, is never taken by omission. Without `https`, it must be set to false, and the listener takes the rules of the services. | <pre>object({<br/>    port              = optional(number, 80)<br/>    redirect_to_https = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_https"></a> [https](#input\_https) | HTTPS listener of an Application Load Balancer, or null to create none.<br/><br/>- `certificate_arn`: ARN of the default certificate: one from ACM, already issued, or a server certificate from IAM. The listener uses it when the client asks for no domain, or for one that no other certificate has. The certificate of a service is added next to it, by the service.<br/>- `ssl_policy`: security policy, which says the TLS versions and the ciphers that the listener accepts. Defaults to `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`, the one AWS recommends, with TLS 1.2 and 1.3.<br/>- `port`: port the listener takes requests on. Defaults to 443. | <pre>object({<br/>    certificate_arn = string<br/>    ssl_policy      = optional(string, "ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09")<br/>    port            = optional(number, 443)<br/>  })</pre> | `null` | no |
| <a name="input_idle_timeout"></a> [idle\_timeout](#input\_idle\_timeout) | Time a connection to an Application Load Balancer stays open with no data going through, from 1 to 4000 seconds, or null for the 60 seconds of AWS. The application must keep its idle connections for longer, or a request may reach it on a connection that it has just closed. | `number` | `null` | no |
| <a name="input_internal"></a> [internal](#input\_internal) | Whether the load balancer has only private addresses. Set to false, with public subnets, to open it to the internet. Changing it recreates the load balancer, with another DNS name. When services of the same configuration use the load balancer, change `name` too, because the new one is created before the old one is deleted. | `bool` | `true` | no |
| <a name="input_logs"></a> [logs](#input\_logs) | Logs of the load balancer, sent to an existing S3 bucket, or null for none. Going back to null turns off what was on.<br/><br/>The bucket must be in the region of the load balancer. Its policy must let AWS write under `<prefix>/AWSLogs/<account ID>/`, or under `AWSLogs/<account ID>/` without a prefix. The rest depends on the type:<br/><br/>- An Application Load Balancer writes as `logdelivery.elasticloadbalancing.amazonaws.com`, and only accepts a bucket encrypted with SSE-S3.<br/>- A Network Load Balancer writes as `delivery.logs.amazonaws.com`, which must also be able to read the ACL of the bucket. It accepts a bucket encrypted with SSE-S3 or with a KMS key of yours.<br/><br/>When a log of an Application Load Balancer is turned on, AWS writes a test file to the bucket, and refuses the load balancer if the policy does not let it. With either type, when the same configuration creates the bucket policy, put it in the `depends_on` of the `module` block.<br/><br/>The attributes are:<br/><br/>- `bucket`: name of the bucket.<br/>- `prefix`: start of the name of every file, which must not contain `AWSLogs`. Defaults to none.<br/>- `access`: whether to send the access logs, about each request. A Network Load Balancer only writes them for its TLS listeners. Defaults to true.<br/>- `connection`: whether to send the connection logs, about each connection of a client and why its TLS failed. Only for an Application Load Balancer. Defaults to false.<br/>- `health_check`: whether to send the health check logs, about each check of a target and why it failed. Only for an Application Load Balancer. Defaults to false. | <pre>object({<br/>    bucket       = string<br/>    prefix       = optional(string)<br/>    access       = optional(bool, true)<br/>    connection   = optional(bool, false)<br/>    health_check = optional(bool, false)<br/>  })</pre> | `null` | no |
| <a name="input_security_group"></a> [security\_group](#input\_security\_group) | Security group that the module creates for this load balancer alone, or null to create none. The load balancer uses it along with the ones of `security_group_ids`.<br/><br/>- `vpc_id`: ID of the VPC of the subnets.<br/>- `ingress_rules`: who may connect to the load balancer, on the ports of the listeners. Set to `{}` to let nobody in.<br/>- `egress_rules`: where the load balancer may connect to. Defaults to none, which is enough for the services of the `ecs-service` module: each one writes the rule that lets the load balancer out to its tasks.<br/><br/>A rule is identified in the state by its key. To rename a key, use `terraform state mv` first: AWS refuses a rule equal to one that the group already has. Each rule has exactly one of the last four attributes:<br/><br/>- `description`: what the rule is for.<br/>- `ip_protocol`: `tcp`, `udp`, `icmp`, `icmpv6`, the number of another protocol, or `-1` for all of them.<br/>- `from_port`: first port, or the type with ICMP. Leave it out with `-1`.<br/>- `to_port`: last port, included, or the code with ICMP. Leave it out with `-1`.<br/>- `cidr_ipv4`: range of IPv4 addresses, such as `10.0.0.0/16`.<br/>- `cidr_ipv6`: range of IPv6 addresses, such as `fd00:1234::/32`. The load balancer only has IPv4 addresses, so such a rule has no effect on it.<br/>- `prefix_list_id`: ID of a prefix list, such as the one AWS keeps with the addresses of CloudFront.<br/>- `referenced_security_group_id`: ID of another security group, for the resources that use it. | <pre>object({<br/>    vpc_id = string<br/>    ingress_rules = map(object({<br/>      description                  = optional(string)<br/>      ip_protocol                  = string<br/>      from_port                    = optional(number)<br/>      to_port                      = optional(number)<br/>      cidr_ipv4                    = optional(string)<br/>      cidr_ipv6                    = optional(string)<br/>      prefix_list_id               = optional(string)<br/>      referenced_security_group_id = optional(string)<br/>    }))<br/>    egress_rules = optional(map(object({<br/>      description                  = optional(string)<br/>      ip_protocol                  = string<br/>      from_port                    = optional(number)<br/>      to_port                      = optional(number)<br/>      cidr_ipv4                    = optional(string)<br/>      cidr_ipv6                    = optional(string)<br/>      prefix_list_id               = optional(string)<br/>      referenced_security_group_id = optional(string)<br/>    })), {})<br/>  })</pre> | `null` | no |
| <a name="input_security_group_ids"></a> [security\_group\_ids](#input\_security\_group\_ids) | IDs of existing security groups for the load balancer, at least one unless `security_group` is set. Together, the groups must let the clients in, on the ports of the listeners, and the load balancer out to the services. AWS only gives a Network Load Balancer its first group at the creation, so importing one without any and applying recreates it. | `list(string)` | `[]` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags of the load balancer, of its listeners and of its security group, but not of the rules of the group. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_arn"></a> [arn](#output\_arn) | Load balancer ARN, on which a service behind a Network Load Balancer creates its listener. |
| <a name="output_arn_suffix"></a> [arn\_suffix](#output\_arn\_suffix) | Final part of the load balancer ARN, which identifies it in the CloudWatch metrics. |
| <a name="output_dns_name"></a> [dns\_name](#output\_dns\_name) | DNS name of the load balancer, for the alias record of a domain. |
| <a name="output_http_listener_arn"></a> [http\_listener\_arn](#output\_http\_listener\_arn) | ARN of the HTTP listener, or null when there is none. The services only add their rules to it when it does not redirect to HTTPS. |
| <a name="output_https_listener_arn"></a> [https\_listener\_arn](#output\_https\_listener\_arn) | ARN of the HTTPS listener, where the services add their rules, or null when there is none. |
| <a name="output_name"></a> [name](#output\_name) | Load balancer name. |
| <a name="output_security_group_id"></a> [security\_group\_id](#output\_security\_group\_id) | ID of the security group created for the load balancer, or null when there is none. |
| <a name="output_vpc_id"></a> [vpc\_id](#output\_vpc\_id) | ID of the VPC of the load balancer, for a configuration that finds the load balancer in another state. In the same configuration, take the VPC from where it was declared: while the load balancer is being replaced, the plan does not know this output, and would replace what depends on it. |
| <a name="output_zone_id"></a> [zone\_id](#output\_zone\_id) | ID of the Route 53 zone of the DNS name, which an alias record requires. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-26)

- :twisted_rightwards_arrows:**[PR #197](https://github.com/ThiagoPanini/tfbox/pull/197)** - feat: acrescenta o módulo load-balancer e liga o ecs-service a ele
- feat(load-balancer): cria um Application Load Balancer com listener HTTP<br><br>O módulo cria um Application Load Balancer para vários serviços dividirem, e o listener HTTP dele. O target group e a regra ficam com cada serviço, então um serviço novo não muda nada aqui. O pedido que nenhum serviço atende recebe um 404, sem corpo.<br><br>O load balancer nasce interno e protegido contra exclusão, descarta cabeçalhos inválidos e usa só os security groups informados em `security_group_ids`, pelo menos um: sem nenhum, a AWS usaria o grupo padrão da VPC. O endereço público é pedido com `internal = false`, e o HTTP puro, com `http = { redirect_to_https = false }`.<br><br>Mudar `name`, `type` ou `internal` recria o load balancer, com outro nome DNS, e a proteção faz a AWS recusar. Para recriar ou apagar de propósito, aplique antes com `deletion_protection = false`.<br><br>Os outputs trazem o que um serviço precisa para criar a regra dele (`http_listener_arn` e `vpc_id`) e o que um registro de domínio precisa (`dns_name` e `zone_id`). O módulo não cria certificado nem registro de domínio.<br><br>Exige o provider AWS 6.33 ou mais novo.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(load-balancer): acrescenta HTTPS, redirecionamento e security group criado<br><br>O objeto `https` cria o listener HTTPS só com o ARN de um certificado, do ACM ou do IAM. A política de TLS padrão é a `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`, que a AWS recomenda hoje, e não a de 2016 que o provider aplica quando ela falta. O pedido que nenhum serviço atende recebe um 404, como no HTTP.<br><br>Com `https`, o listener de `http` só redireciona o cliente para ele, com um 301, e as regras dos serviços ficam no HTTPS. Para servir HTTP puro, com ou sem `https`, use `redirect_to_https = false`. Nada escuta na porta 80 se `http` não for informado, e um Application precisa de `https`, `http` ou os dois.<br><br>O objeto `security_group` cria um security group só do load balancer, com o nome dele e as regras informadas, no mesmo formato do módulo `ecs-service`. O módulo não acrescenta regra nenhuma: com `ingress_rules = {}`, ninguém entra. O grupo criado vale junto dos de `security_group_ids`, que passa a poder ficar vazio.<br><br>As tags valem também para o listener HTTPS e para o security group, mas não para as regras dele. Os outputs novos são `https_listener_arn` e `security_group_id`, `null` quando o módulo não cria o recurso.<br><br>O módulo continua sem criar certificado. O exemplo `complete` gera um autoassinado, que só serve para teste.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(load-balancer): envia os logs para um bucket existente<br><br>O objeto `logs` manda os logs do load balancer para um bucket que já existe: os de acesso, ligados por padrão, e, a pedido, os de conexão e os de health check, que dizem por que uma tarefa foi reprovada. Sem `logs`, nada é enviado, e voltar a `null` desliga o que estava ligado.<br><br>O módulo não cria o bucket nem a política dele. O bucket precisa estar na região do load balancer e usar a criptografia SSE-S3, a única que o Application Load Balancer aceita. O exemplo `complete` mostra a política que ele precisa, com o principal `logdelivery.elasticloadbalancing.amazonaws.com`.<br><br>Ao ligar cada log, a AWS grava um arquivo de teste no bucket e recusa o load balancer se a política não deixar. Se a mesma configuração cria a política, ponha-a no `depends_on` do bloco `module`.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>
- feat(load-balancer): cria também um Network Load Balancer<br><br>`type` passa a aceitar `network`. O Network nasce interno, protegido contra exclusão e sempre com security group, criado pelo módulo ou recebido, porque a AWS não aceita pôr um depois. Ele não escuta em porta nenhuma até um serviço trazer a sua: o `ecs-service` cria o listener a partir do `arn` do load balancer.<br><br>Cada ponto de entrada alcança as tarefas de todas as zonas, e `cross_zone = false` desliga isso quando o custo de transferência pesar. `addresses` dá um endereço fixo por subnet: um Elastic IP, num load balancer público, ou um IP privado, num interno. As subnets podem ser criadas no mesmo `apply`. `logs` vale para os dois tipos, mas o Network só tem o log de acesso, que a AWS só grava para listeners TLS. O exemplo `complete` mostra a política do bucket para cada tipo.<br><br>Uma opção do tipo errado agora é erro no `plan`, porque o provider a ignoraria em silêncio: `https`, `http`, `idle_timeout`, `logs.connection` e `logs.health_check` só valem no Application, e `cross_zone` e `addresses`, só no Network.<br><br>Para retirar ou trocar uma subnet de um Network, ou mudar um endereço fixo, troque o `name` no mesmo `apply`: isso exige outro load balancer, e com o nome antigo a AWS pode recusar a mudança. O mesmo vale para `type` e `internal`, nos dois tipos, quando serviços da mesma configuração usam o load balancer. As descrições das variáveis explicam cada caso.<br><br>Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:ThiagoPanini/tfbox#197 -->