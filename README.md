## Access control

The role trusts only Riskified's role (`iam_role_assume_role_arn`) and only when the request carries your external ID (`iam_role_external_id`). This is the setup AWS recommends for giving a third party access to your account.

Don't restrict the role by IP address. Riskified's calls to AWS STS travel over AWS's private network and carry no source IP, so any `aws:SourceIp` condition makes AWS deny them.

### Upgrading from a version with `allowed_ip_ranges`

Earlier versions had an `allowed_ip_ranges` variable that added an `IPRestriction` inline policy to the role. If you set it, remove `allowed_ip_ranges` from your variables and run `terraform apply`. The plan removes the `IPRestriction` inline policy. If you also added an IP condition to the role's trust policy by hand, remove it too.

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.2.2 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 5.58.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_iam_role.r](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_description"></a> [description](#input\_description) | The description of the IAM role. | `string` | n/a | yes |
| <a name="input_iam_role_assume_role_arn"></a> [iam\_role\_assume\_role\_arn](#input\_iam\_role\_assume\_role\_arn) | The ARN of the role that can assume this role. | `string` | `"arn:aws:iam::164676829276:role/k8s-production-cortex-control-center-assumer-role"` | no |
| <a name="input_iam_role_external_id"></a> [iam\_role\_external\_id](#input\_iam\_role\_external\_id) | The external ID to use in the assume role policy. | `string` | `"123468456"` | no |
| <a name="input_kms_key_arn"></a> [kms\_key\_arn](#input\_kms\_key\_arn) | The ARN of the KMS key to use in the IAM role policy. | `string` | `null` | no |
| <a name="input_max_session_duration"></a> [max\_session\_duration](#input\_max\_session\_duration) | The maximum session duration for the IAM role. | `number` | `28800` | no |
| <a name="input_name"></a> [name](#input\_name) | The name of the IAM role. | `string` | n/a | yes |
| <a name="input_path"></a> [path](#input\_path) | The path in which to create the IAM role. | `string` | `"/"` | no |
| <a name="input_policy"></a> [policy](#input\_policy) | A list of inline policies to attach to the IAM role. | <pre>list(object({<br>    name       = string<br>    policy_arn = string<br>  }))</pre> | `[]` | no |
| <a name="input_region"></a> [region](#input\_region) | The region in which the resources will be created. | `string` | `"us-east-1"` | no |
| <a name="input_s3_bucket_name"></a> [s3\_bucket\_name](#input\_s3\_bucket\_name) | The name of the S3 bucket to use in the IAM role policy. | `string` | n/a | yes |
| <a name="input_tags"></a> [tags](#input\_tags) | A map of tags to assign to the resources. | `map(string)` | `{}` | no |

## Outputs

No outputs.
