
# terraform-aws-s3-anti-virus

Creates AWS Lambda functions to do anti-virus scanning of objects in AWS S3 using [bucket-antivirus-function](https://github.com/trussworks/bucket-antivirus-function).

This is a maintained fork of [trussworks/terraform-aws-s3-anti-virus](https://github.com/trussworks/terraform-aws-s3-anti-virus), which is no longer updated and hardcodes the `python3.9` Lambda runtime. AWS deprecated that runtime on 2025-12-15 and blocks creating functions on it from 2027-07-29. The differences from upstream are:

* The Lambda runtime is a variable, `runtime`, and defaults to `python3.15`.

Everything else is unchanged and the inputs are compatible, so moving from upstream is a matter of changing the `source`. The `lambda_package` you deploy has to be built for the runtime you choose, and must provide the handlers `scan.lambda_handler` and `update.lambda_handler`. See [Lambda package](#lambda-package): the upstream package can no longer download definitions, so you need a package built with ClamAV 1.x.

NOTE: It is a good idea to make `lambda_version` match the version of the package you are deploying.

## Lambda package

This module only deploys the Lambda functions; you supply the zip in S3 (`lambda_s3_bucket`, `lambda_package` and `lambda_version`, or `lambda_package_key`). The package must provide the handlers `scan.lambda_handler` and `update.lambda_handler`.

**The upstream package does not work any more.** The build instructions of [trussworks/bucket-antivirus-function](https://github.com/trussworks/bucket-antivirus-function) (and its source, bluesentry/bucket-antivirus-function) produce a package with ClamAV 0.103.8 on Amazon Linux 2. The ClamAV CDN now rejects `freshclam` from that version with `403 Blocked by CDN`, so the update function can no longer download virus definitions. Neither repository has had code changes since 2023 (the source is archived), so this will not be fixed there.

A package that works with this module needs, at least:

* ClamAV 1.x (the 1.4 LTS series), built for the `runtime` you deploy. The runtimes from `python3.12` on (including the default, `python3.15`) run on Amazon Linux 2023 (glibc 2.34), where the official ClamAV binary RPM from Cisco Talos should work (untested here). Only the legacy `python3.9` runtime (Amazon Linux 2, glibc 2.26) is too old for that RPM, which needs glibc 2.28, so there you have to compile ClamAV from source.
* Every shared library `clamscan` and `freshclam` need that the Lambda runtime does not provide, bundled next to them in `bin/`. The public Lambda container image has more libraries than the real runtime, so test the zip on a real function and not only in the container.
* The `freshclam` user argument passed as two argv entries (`"-u", user`, not `"-u user"`), which ClamAV 1.x requires.
* On Python 3.12 and later, no `distutils` (upstream `scan.py` imports `distutils.util.strtobool`).

Test a candidate package by deploying it to a throwaway function pair: run the update function, then scan the EICAR test file and a clean file.

Creates the following resources for anti-virus updates:

* IAM role for Lambda function to update Anti-Virus databases in S3
* CloudWatch Event to trigger function on a schedule.
* AWS Lambda function to download Anti-Virus databases files to S3

Creates the following resources for anti-virus scanning:

* IAM role for Lambda function to scan files in S3
* S3 Event to trigger function on object creation
* AWS Lambda function to scan S3 object and send alert to slack if any objects are infected and quarantined.


## Usage

```hcl
module "s3_anti_virus" {
  source = "github.com/theherk/terraform-aws-s3-anti-virus?ref=v6.0.0"

  name_scan   = "s3-anti-virus-scan"
  name_update = "s3-anti-virus-updates"

  lambda_s3_bucket = "lambda-builds-us-west-2"
  lambda_package_key   = "lambda.zip"

  av_update_minutes = "180"
  av_scan_buckets   = ["bucket-name"]

  av_definition_s3_bucket   = "av-update-bucket-name"
  av_definition_s3_prefix   = "anti-virus"

  tags = {
    "Environment" = "my-environment"
    "Purpose"     = "s3-anti-virus"
    "Terraform"   = "true"
  }
}
```

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| terraform | >= 1.0 |
| aws | >= 3.0 |

## Providers

| Name | Version |
| ---- | ------- |
| aws | >= 3.0 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_cloudwatch_event_rule.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) | resource |
| [aws_cloudwatch_event_target.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target) | resource |
| [aws_cloudwatch_log_group.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_cloudwatch_log_group.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_iam_role.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_lambda_function.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_lambda_function.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_lambda_permission.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission) | resource |
| [aws_lambda_permission.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission) | resource |
| [aws_s3_bucket_notification.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_notification) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.assume_role_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.assume_role_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.main_update](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_partition.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/partition) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |
| [aws_s3_bucket.main_scan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/s3_bucket) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| av_definition_s3_bucket | Bucket containing antivirus database files. | `string` | n/a | yes |
| av_definition_s3_prefix | Prefix for antivirus database files. | `string` | `"clamav_defs"` | no |
| av_delete_infected_files | Set it True in order to delete infected values. | `string` | `"False"` | no |
| av_scan_buckets | A list of S3 bucket names to scan for viruses. | `list(string)` | n/a | yes |
| av_scan_start_sns_arn | SNS topic ARN to publish notification about start of scan (optional). | `string` | `""` | no |
| av_status_sns_arn | SNS topic ARN to publish scan results (optional). | `string` | `""` | no |
| av_status_sns_publish_clean | Publish AV_STATUS_CLEAN results to AV_STATUS_SNS_ARN. | `string` | `"True"` | no |
| av_status_sns_publish_infected | Publish AV_STATUS_INFECTED results to AV_STATUS_SNS_ARN. | `string` | `"True"` | no |
| av_update_minutes | How often to download updated Anti-Virus databases. | `string` | `180` | no |
| cloudwatch_kms_arn | The arn of the kms key used for encrypting the cloudwatch log groups created by this module. | `string` | `""` | no |
| cloudwatch_logs_retention_days | Number of days to keep logs in AWS CloudWatch. | `string` | `90` | no |
| kms_key_sns_arn | ARN of the KMS Key to use for SNS Encryption | `string` | `""` | no |
| lambda_package | The name of the lambda package. Used for a directory tree and zip file. | `string` | `"anti-virus"` | no |
| lambda_package_key | The object key for the lambda distribution. If given, the value is used as the key in lieu of the value constructed using `lambda_package` and `lambda_version`. | `string` | `null` | no |
| lambda_s3_bucket | The name of the S3 bucket used to store the Lambda builds. | `string` | n/a | yes |
| lambda_version | The version the Lambda function to deploy. | `any` | n/a | yes |
| memory_size | Lambda memory allocation, in MB | `string` | `2048` | no |
| name_scan | Name for resources associated with anti-virus scanning | `string` | `"s3-anti-virus-scan"` | no |
| name_update | Name for resources associated with anti-virus updating | `string` | `"s3-anti-virus-updates"` | no |
| permissions_boundary | ARN of the boundary policy to attach to IAM roles. | `string` | `null` | no |
| runtime | The Lambda runtime for both functions. Must match the runtime the deployed package was built for. | `string` | `"python3.15"` | no |
| skip_s3_notification | Boolean indicating if the bucket notification should not be added. This module implementation will not operate without a bucket notification. However, since bucket notifications can only be managed once, if an implementer wants additional notifications on the bucket, they must be managed outside this module. If you give this variable as `true`, you *must* add a bucket notification to the lambda given in outputs as `scan_lambda_function_arn`. See [this issue (#510) on the provider](https://github.com/hashicorp/terraform-provider-aws/issues/501#issuecomment-445106037) for more details on the topic. | `bool` | `false` | no |
| tags | A map of tags to add to all resources. | `map(string)` | `{}` | no |
| timeout_seconds | Lambda timeout, in seconds | `string` | `300` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| scan_aws_cloudwatch_log_group_arn | ARN for the Anti-Virus Scanning Cloudwatch LogGroup. |
| scan_aws_cloudwatch_log_group_name | The Anti-Virus Scanning Cloudwatch LogGroup name. |
| scan_lambda_function_arn | ARN for the Anti-Virus Scanning lambda function. |
| scan_lambda_function_iam_role_arn | Name of the Anti-Virus Scanning lambda role. |
| scan_lambda_function_iam_role_name | Name of the Anti-Virus Scanning lambda role. |
| scan_lambda_function_name | The Anti-Virus Scanning lambda function name. |
| scan_lambda_function_version | Current version of the Anti-Virus Scanning lambda function. |
| update_aws_cloudwatch_log_group_arn | ARN for the Anti-Virus Definitions Cloudwatch LogGroup. |
| update_aws_cloudwatch_log_group_name | The Anti-Virus Definitions Cloudwatch LogGroup name. |
| update_lambda_function_arn | ARN for the Anti-Virus Definitions lambda function. |
| update_lambda_function_iam_role_arn | ARN of the Anti-Virus Definitions lambda role. |
| update_lambda_function_iam_role_name | Name of the Anti-Virus Definitions lambda role. |
| update_lambda_function_name | The Anti-Virus Definitions lambda function name. |
| update_lambda_function_version | Current version of the Anti-Virus Definitions lambda function. |
<!-- END_TF_DOCS -->
