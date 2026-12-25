# Batch Compute Environment - optional ephemeral storage

Terraform module creates a AWS Batch compute Environment using SPOT-EC2 instances with optional ephemeral storage.

If ephemeral storage is selected (default), Compute Environment will choose from R5d and C5d EC2 instance families 
and mount one of the available ephemeral storage device (SSD drive) as `/tmp`. 
It will use the second available ephemeral storage device as SWAP drive.

Supports both x86_64 (default) and arm64 (Graviton) via the `architecture`
input -- set it to `"arm64"` and pass Graviton instance types (e.g.
`r7gd`/`c7gd` instead of `r5d`/`c5d`) via `instance_types` to run this
compute environment on Graviton.

## Requirements

| Name | Version |
|------|---------|
| terraform | >=0.12.13, < 0.14 |


## Providers

| Name | Version |
|------|---------|
| aws | >= 4.21, < 5 |
| local | n/a |
| template | n/a |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| allocation\_strategy | BEST\_FIT, BEST\_FIT\_PROGRESSIVE, SPOT\_CAPACITY\_OPTIMIZED or SPOT\_PRICE\_CAPACITY\_OPTIMIZED; `null` keeps the AWS default (BEST\_FIT). Changing it replaces the compute environment. | `string` | `null` | no |
| ami\_id | ID of the ECS-optimized AMI to use, which must match `architecture`. `null` uses the newest one, so applying after AWS releases a new AMI replaces the compute environment and terminates its running jobs. Changing it does the same. | `string` | `null` | no |
| architecture | CPU architecture for the compute environment's AMI and instances: "x86_64" or "arm64" (Graviton). When "arm64", instance\_types must also be overridden with Graviton instance types. | `string` | `"x86_64"` | no |
| bid\_percentage | n/a | `number` | `100` | no |
| compute\_environment\_name | n/a | `string` | `"ephemeral_storage"` | no |
| ebs\_volume\_size | n/a | `number` | `8` | no |
| ecs\_role\_policy\_arns | n/a | `list(string)` | n/a | yes |
| instance\_types | n/a | `list(string)` | <pre>[<br>  "r5d.4xlarge",<br>  "r5d.8xlarge",<br>  "r5d.12xlarge",<br>  "r5d.16xlarge",<br>  "r5d.24xlarge",<br>  "c5d.12xlarge",<br>  "c5d.18xlarge",<br>  "c5d.24xlarge"<br>]</pre> | no |
| key\_pair | n/a | `string` | n/a | yes |
| launch\_type | n/a | `string` | `"SPOT"` | no |
| max\_vcpus | n/a | `number` | `256` | no |
| min\_vcpus | n/a | `number` | `0` | no |
| project | n/a | `string` | n/a | yes |
| security\_group\_ids | n/a | `list(string)` | n/a | yes |
| subnets | n/a | `list(string)` | n/a | yes |
| suffix | n/a | `string` | `""` | no |
| tags | n/a | `map(string)` | n/a | yes |
| use\_ephemeral\_storage | n/a | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| arn | n/a |


## Usage

```terraform
module "compute_environment_ephemeral_storage" {
  source               = "git::git@github.com:wri/gfw-terraform-modules.git//modules/compute_environment_ephemeral_storage?ref=v0.0.1"
  project              = "my-project"
  key_pair             = "my-key"
  subnets              = aws_subnet.public.*.id
  tags                 = { Name = my-project }
  security_group_ids   = [aws_security_group.default.id]
  ecs_role_policy_arns = [data.templatefile.ecs_policy.rendered]
}
```
