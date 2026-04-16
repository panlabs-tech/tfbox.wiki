# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_glue_job" {
  source = "git::https://github.com/ThiagoPanini/tfbox.git?ref=aws/glue-job/v0.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_s3_object.glue_assets](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_glue_assets_local_application_folder"></a> [glue\_assets\_local\_application\_folder](#input\_glue\_assets\_local\_application\_folder) | The local file path to the application folder containing Glue scripts. | `string` | n/a | yes |
| <a name="input_glue_assets_s3_bucket_name"></a> [glue\_assets\_s3\_bucket\_name](#input\_glue\_assets\_s3\_bucket\_name) | The name of the S3 bucket where application scripts are stored. | `string` | n/a | yes |
| <a name="input_main_script_local_path"></a> [main\_script\_local\_path](#input\_main\_script\_local\_path) | The local file path to the main application script that holds the ETL logic. | `string` | n/a | yes |
| <a name="input_file_extensions_to_upload"></a> [file\_extensions\_to\_upload](#input\_file\_extensions\_to\_upload) | List of file extensions in the application folder that should be uploaded to S3. | `list(string)` | <pre>[<br/>  ".py",<br/>  ".sql",<br/>  ".json",<br/>  ".txt"<br/>]</pre> | no |
| <a name="input_glue_assets_s3_key_prefix"></a> [glue\_assets\_s3\_key\_prefix](#input\_glue\_assets\_s3\_key\_prefix) | The S3 key prefix (folder path) within the bucket for application scripts. | `string` | `"glue-scripts"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_fileset_pattern"></a> [fileset\_pattern](#output\_fileset\_pattern) | n/a |
| <a name="output_glue_assets"></a> [glue\_assets](#output\_glue\_assets) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2026-04-16)

- [PR #35](https://github.com/ThiagoPanini/tfbox/pull/35) - pr(main): refs/heads/feature/tfbox-catalog -> main
- feat: initializing the glue job module by uploading glue assets to s3
- Merge remote-tracking branch 'origin/feature/glue-job-module' into feature/tfbox-catalog