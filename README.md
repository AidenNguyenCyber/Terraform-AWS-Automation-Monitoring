# AWS Automation and Monitoring with Terraform

**CloudWatch monitoring and logging · EC2 resource management · S3 versioning**  
KodeKloud: Nautilus DevOps hands-on Terraform labs

![Owl-themed AWS automation and monitoring illustration](images/automation-monitoring-cover.jpg)

## Overview

I completed **four independent Terraform labs** focused on tasks that come after initial cloud infrastructure deployment: defining a CPU alarm, preparing centralized logging, changing an existing EC2 instance's size, and enabling versioning on an existing S3 bucket.

I defined or updated the resources in Terraform, reviewed each plan, applied the change, and checked the output.

I completed the four KodeKloud exercises separately. They did not form a connected environment or a working monitoring system.

**Technologies:** Terraform · AWS provider · Amazon CloudWatch · Amazon EC2 · Amazon S3 · Linux CLI · HCL · Terraform state

## The Four Labs

| Lab | Area | What I configured | Verified Terraform result |
|---|---|---|---|
| 11 | CloudWatch alarm | `CPUUtilization` threshold above 80% | 1 resource added |
| 21 | CloudWatch Logs | Log group and dependent log stream | 2 resources added |
| 25 | EC2 management | Change `t2.micro` to `t2.nano` | 1 resource changed in place |
| 28 | S3 protection | Enable versioning on an existing bucket | 1 resource added |

![Conceptual overview of four separate Terraform automation and monitoring exercises](images/automation-monitoring-overview.png)

*The overview separates the labs. Actual Terraform execution output is shown in the screenshots under each section.*

## 1. CloudWatch CPU Alarm: Lab 11

**Scenario:** The Nautilus DevOps team wanted to define a repeatable CPU monitoring rule for its AWS environment. The exercise used a CloudWatch metric alarm rather than configuring a threshold manually through the console.

In `main.tf`, I created an `aws_cloudwatch_metric_alarm` resource:

```hcl
resource "aws_cloudwatch_metric_alarm" "nautilus" {
  alarm_name          = "nautilus-alarm"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
}
```

The configuration uses the **average CPU utilization over a five-minute period** and evaluates one such period against the threshold of 80. The `AWS/EC2` namespace identifies the metric family, while `GreaterThanThreshold` specifies the comparison.

**Result:** `terraform apply` reported **1 added, 0 changed, 0 destroyed**, creating `nautilus-alarm`.

![Terraform output confirming creation of the CloudWatch CPU alarm](images/01-cloudwatch-cpu-alarm.png)

The alarm configuration did not include an EC2 `InstanceId` dimension or an action. I created the resource, but did not test monitoring of a specific instance, a threshold breach, or a notification. A follow-up exercise would add the intended instance and test the alarm.

## 2. CloudWatch Log Group and Stream: Lab 21

**Scenario:** Centralized logs can make application troubleshooting easier, but applications first need a destination for their log events. This lab created the basic CloudWatch Logs structure.

I configured a log group and a log stream in `main.tf`:

```hcl
resource "aws_cloudwatch_log_group" "xfusion" {
  name = "xfusion-log-group"
}

resource "aws_cloudwatch_log_stream" "xfusion" {
  name           = "xfusion-log-stream"
  log_group_name = aws_cloudwatch_log_group.xfusion.name
}
```

The stream uses `aws_cloudwatch_log_group.xfusion.name` to refer to its group, so I only needed to define the name once. Terraform can recognize this dependency and create the log group before its stream.

**Result:** The apply output showed the log group being created first, followed by the stream: **2 added, 0 changed, 0 destroyed**.

![Terraform output confirming creation of a CloudWatch log group and log stream](images/02-cloudwatch-logging.png)

The group and stream were ready, but I did not configure an application or CloudWatch Agent to send events. Log collection, searches, and alerts remained untested. The resource reference let Terraform handle the creation order.

## 3. Resize an Existing EC2 Instance: Lab 25

**Scenario:** The team wanted to reduce the compute capacity of an underutilized instance, `xfusion-ec2`, without replacing the server. This was a change-management exercise, different from the earlier labs that created new resources.

The existing EC2 resource was already represented in Terraform state. In `main.tf`, I changed the instance type while leaving its other settings unchanged:

```hcl
# Existing aws_instance.ec2 configuration
# Before
instance_type = "t2.micro"

# After
instance_type = "t2.nano"
```

Terraform state associated `aws_instance.ec2` with the existing AWS instance ID. That association mattered: changing the configuration alone would not be enough to identify the right existing resource without the state mapping.

During `terraform plan`, the instance was marked for an **in-place update**, not replacement. The apply operation refreshed the managed resource, modified the instance, and finished with **0 added, 1 changed, 0 destroyed**.

![Terraform output verifying the EC2 instance size changed in place](images/03-ec2-instance-resize.png)

I checked the plan carefully here because an in-place update and a replacement would affect the existing server differently.

Terraform reported a successful in-place change from `t2.micro` to `t2.nano`. I did not capture the final running state, uptime, or cost savings. For a production resize, I would plan for a possible stop/start interruption and check the workload afterward.

## 4. Enable S3 Bucket Versioning: Lab 28

**Scenario:** The team needed a way to retain previous versions of objects in an existing S3 bucket, reducing the risk associated with accidental overwrites or deletions.

The bucket `datacenter-s3-295514226` was already managed by Terraform. I added a separate versioning resource and linked it to the existing bucket's ID:

```hcl
resource "aws_s3_bucket_versioning" "datacenter" {
  bucket = aws_s3_bucket.s3_ran_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

Here, `aws_s3_bucket.s3_ran_bucket.id` points to the existing bucket resource. The new configuration controls versioning **without creating a new bucket**.

**Result:** Terraform reported **1 added, 0 changed, 0 destroyed** for the versioning resource. The screenshot shows its creation completed successfully.

![Terraform output confirming S3 bucket versioning was enabled](images/04-s3-bucket-versioning.png)

The apply output also included a **deprecation warning** for `acl = "private"` in the existing bucket configuration. This warning did not block the versioning change. For maintainable configurations, ACLs should be managed using the current provider-supported approach rather than leaving deprecated arguments in place.

I enabled versioning without uploading, overwriting, deleting, or restoring sample objects. A recovery test would be the next step. Versioning also needs to fit the workload's wider backup and retention plan.

---

## Terraform Workflow and Verification

For each exercise, I followed the same basic sequence:

```bash
terraform init
terraform plan
terraform apply
```

- **`init`** prepared the working directory and providers.
- **`plan`** showed the intended create or update operations before changing infrastructure.
- **`apply`** executed the reviewed configuration and reported the result.

I checked the Terraform execution output for each change. The table separates those results from application and service tests that I did not perform.

| Lab | What was confirmed | What was not tested |
|---|---|---|
| CPU alarm | Alarm resource created | Instance-specific alarm state or notifications |
| CloudWatch Logs | Group and stream created | Log events sent or searched |
| EC2 resize | Existing instance updated in place | Final running state or measured savings |
| S3 versioning | Versioning resource enabled | Object version restoration |

## Troubleshooting and Practical Lessons

The main lessons came from reading the plans, resource references, and provider warnings.

**Resource references and dependencies.** In the logging and S3 labs, referring to an existing Terraform resource made the relationship explicit. I learned why this is safer and easier to maintain than repeatedly hardcoding names or IDs.

**Create versus update.** In Lab 25, the plan showed one existing EC2 resource changing in place. Reading the plan before applying matters because unexpectedly replacing a resource could disrupt a workload.

**Warnings are different from failures.** Lab 28 completed even though the AWS provider warned about the deprecated S3 bucket ACL argument. The deployment worked, but the warning identified configuration that should eventually be updated.

**Test the service after configuration.** On a repeat run, I would trigger the alarm, send an event to the stream, and restore an older object version. Those checks would take the exercises beyond successful resource creation.

## What I practiced

I practiced updating existing resources as well as creating new ones. Reading the plan helped me see whether Terraform would add, change, or replace a resource, while state and references connected the configuration to the intended targets. The next work would be service testing; these labs did not include a production deployment or measured savings.

**Skills practiced:** Terraform / HCL · CloudWatch metric alarms · CloudWatch Logs · AWS EC2 instance management · S3 versioning · Resource references · Terraform state · Infrastructure change review · AWS operational fundamentals