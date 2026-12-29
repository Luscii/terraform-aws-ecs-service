# terraform-aws-ecs-service
Create a ECS (fargate) service following Luscii standards

## Usage

From 2.0.3 on, every release is in our private Terraform registry:

```terraform
module "service" {
  source  = "registry.connectstudios.com/luscii/ecs-service/aws"
  version = "~> 2.0"

  # ...
}
```

`terraform init` then needs a login to the registry:
[on your own machine or in GitHub Actions](https://github.com/OmronHealthCare-OHI/terraform-credentials-registry#readme).
A published version can't be changed or removed, so to correct one, release a new
one.

Without a login, use the module from GitHub:
`git::https://github.com/Luscii/terraform-aws-ecs-service?ref=2.0.3`.

## Examples

### With Load Balancer
```terraform
module "lb_service" {

}
```

### Without Load Balancer (Service Connect only)

```terraform
module "sc_service" {

}
```

### With Service Connect and DNS-based Service Discovery

This example demonstrates how to configure both Service Connect (for ECS-to-ECS communication) and traditional DNS-based service discovery (for non-ECS clients like EC2 instances or Lambda functions).

```terraform
# Create a private DNS namespace for service discovery
resource "aws_service_discovery_private_dns_namespace" "main" {
  name = "internal.example.com"
  vpc  = var.vpc_id
}

# ECS service with both Service Connect and DNS discovery
module "api_service" {
  source = "path/to/module"

  name             = "api"
  ecs_cluster_name = "my-cluster"
  vpc_id           = var.vpc_id
  subnets          = var.private_subnet_ids

  task_cpu    = 256
  task_memory = 512

  execution_role = {
    name = aws_iam_role.execution.name
    arn  = aws_iam_role.execution.arn
  }

  task_role = {
    name = aws_iam_role.task.name
    arn  = aws_iam_role.task.arn
  }

  container_definitions = [
    {
      name  = "app"
      image = "my-app:latest"

      port_mappings = [
        {
          containerPort = 8080
          protocol      = "tcp"
          name          = "http"
        }
      ]

      log_configuration = {
        logDriver = "awslogs"
        options = {
          "awslogs-group"         = "/ecs/my-app"
          "awslogs-region"        = "eu-west-1"
          "awslogs-stream-prefix" = "app"
        }
      }
    }
  ]

  # Service Connect for ECS-to-ECS communication
  service_connect_configuration = {
    namespace      = "service-connect-namespace"
    discovery_name = "api"
    port_name      = "http"
    client_alias = {
      dns_name = "api"
      port     = 8080
    }
  }

  # Automatic DNS discovery for non-ECS clients (e.g., bastion EC2 instances)
  # This creates Cloud Map services automatically based on service_connect_configuration
  service_discovery_dns_namespace_ids = [
    aws_service_discovery_private_dns_namespace.main.id
  ]
}
```

**How it works:**
- **ECS services** with Service Connect can reach the API via `api:8080` (using the service mesh)
- **Non-ECS clients** (like bastion EC2 instances) can reach the API via `api.internal.example.com:8080` (using traditional DNS A records)
- The module automatically creates the Cloud Map service using the `client_alias.dns_name` as the service name
- Container name and port are automatically mapped from the `service_connect_configuration.port_name`

### Advanced: Manual Service Registry Configuration

For more control over the service registry configuration, you can manually configure `service_registries`:

```terraform
# Manually create Cloud Map service
resource "aws_service_discovery_service" "api" {
  name = "custom-api-name"

  dns_config {
    namespace_id = aws_service_discovery_private_dns_namespace.main.id

    dns_records {
      ttl  = 60
      type = "A"
    }

    routing_policy = "WEIGHTED"
  }

  health_check_custom_config {}
}

module "api_service" {
  source = "path/to/module"

  # ... other configuration ...

  # Manual service registry configuration
  service_registries = {
    registry_arn   = aws_service_discovery_service.api.arn
    container_name = "app"
    container_port = 8080
  }
}
```

**Note:** You can use both `service_discovery_dns_namespace_ids` (automated) and `service_registries` (manual) simultaneously. The module will combine them automatically.

## Configuration
<!-- BEGIN_TF_DOCS -->
### Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.3 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.41.0 |

### Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.41.0 |

### Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| <a name="module_autoscaling_label"></a> [autoscaling\_label](#module\_autoscaling\_label) | cloudposse/label/null | 0.25.0 |
| <a name="module_autoscaling_scheduled_label"></a> [autoscaling\_scheduled\_label](#module\_autoscaling\_scheduled\_label) | cloudposse/label/null | 0.25.0 |
| <a name="module_autoscaling_target_tracking_label"></a> [autoscaling\_target\_tracking\_label](#module\_autoscaling\_target\_tracking\_label) | cloudposse/label/null | 0.25.0 |
| <a name="module_container_definitions"></a> [container\_definitions](#module\_container\_definitions) | cloudposse/ecs-container-definition/aws | 0.61.2 |
| <a name="module_execution_role_label"></a> [execution\_role\_label](#module\_execution\_role\_label) | cloudposse/label/null | 0.25.0 |
| <a name="module_label"></a> [label](#module\_label) | cloudposse/label/null | 0.25.0 |
| <a name="module_task_role_label"></a> [task\_role\_label](#module\_task\_role\_label) | cloudposse/label/null | 0.25.0 |

### Resources

| Name | Type |
| ---- | ---- |
| [aws_appautoscaling_policy.target](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_policy) | resource |
| [aws_appautoscaling_scheduled_action.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_scheduled_action) | resource |
| [aws_appautoscaling_target.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_target) | resource |
| [aws_ecs_service.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_service) | resource |
| [aws_ecs_task_definition.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_task_definition) | resource |
| [aws_iam_role.execution](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.task](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy.execution_pull_cache](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.task_ecs_exec](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.task_volumes](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy_attachment.execution_ecr_public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.execution_ecs_task](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.task_xray_daemon](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_security_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_service_discovery_service.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/service_discovery_service) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_ecr_pull_through_cache_rule.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ecr_pull_through_cache_rule) | data source |
| [aws_ecs_cluster.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ecs_cluster) | data source |
| [aws_iam_policy_document.assume_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.execution_pull_cache](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.task_ecs_exec](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.task_volumes](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.task_volumes_attached](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_kms_key.pull_through_cache_keys](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/kms_key) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |
| [aws_secretsmanager_secret.pull_through_cache_credentials](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/secretsmanager_secret) | data source |

### Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_add_xray_container"></a> [add\_xray\_container](#input\_add\_xray\_container) | Whether to add the xray daemon container to the task definition | `bool` | `true` | no |
| <a name="input_app_version"></a> [app\_version](#input\_app\_version) | Application version to be added as a tag to the task definition | `string` | `null` | no |
| <a name="input_assign_public_ip"></a> [assign\_public\_ip](#input\_assign\_public\_ip) | Whether the service needs a public ip | `bool` | `false` | no |
| <a name="input_container_definitions"></a> [container\_definitions](#input\_container\_definitions) | List of container definitions, accepts the inputs of the module https://github.com/cloudposse/terraform-aws-ecs-container-definition | <pre>list(object({<br/>    name              = string<br/>    image             = string<br/>    pull_cache_prefix = optional(string, "")<br/><br/>    cpu                = optional(number)<br/>    memory             = optional(number)<br/>    memory_reservation = optional(number)<br/><br/>    depends_on = optional(list(object({<br/>      condition     = string<br/>      containerName = string<br/>      }))<br/>    )<br/>    essential = optional(bool, true)<br/><br/>    port_mappings = optional(list(object({<br/>      containerPort = number<br/>      protocol      = optional(string, "tcp")<br/>      name          = optional(string)<br/>    })))<br/><br/>    mount_points = optional(list(object({<br/>      sourceVolume  = string<br/>      containerPath = string<br/>      readOnly      = optional(bool, false)<br/>    })))<br/><br/>    healthcheck = optional(object({<br/>      command     = list(string)<br/>      interval    = optional(number)<br/>      retries     = optional(number)<br/>      startPeriod = optional(number)<br/>      timeout     = optional(number)<br/>    }))<br/>    entrypoint        = optional(list(string))<br/>    command           = optional(list(string))<br/>    working_directory = optional(string)<br/>    environment = optional(list(object({<br/>      name  = string<br/>      value = string<br/>    })))<br/>    secrets = optional(list(object({<br/>      name      = string<br/>      valueFrom = string<br/>    })))<br/>    log_configuration = optional(object({<br/>      logDriver = string<br/>      options   = optional(map(string))<br/>      secretOptions = optional(list(object({<br/>        name      = string<br/>        valueFrom = string<br/>      })))<br/>    }))<br/>    ulimits = optional(list(object({<br/>      hardLimit = number<br/>      name      = string<br/>      softLimit = number<br/>    })))<br/>    user          = optional(string)<br/>    start_timeout = optional(number)<br/>    stop_timeout  = optional(number)<br/>  }))</pre> | n/a | yes |
| <a name="input_capacity_provider_strategies"></a> [capacity\_provider\_strategies](#input\_capacity\_provider\_strategies) | A list of capacity provider strategies to use for the service | <pre>list(object({<br/>    capacity_provider = string<br/>    base              = optional(number, 0)<br/>    weight            = number<br/>  }))</pre> | `[]` | no |
| <a name="input_container_definitions"></a> [container\_definitions](#input\_container\_definitions) | List of container definitions, accepts the inputs of the module https://github.com/cloudposse/terraform-aws-ecs-container-definition | <pre>list(object({<br/>    name              = string<br/>    image             = string<br/>    pull_cache_prefix = optional(string, "")<br/><br/>    cpu                = optional(number)<br/>    memory             = optional(number)<br/>    memory_reservation = optional(number)<br/><br/>    depends_on = optional(list(object({<br/>      condition     = string<br/>      containerName = string<br/>      }))<br/>    )<br/>    essential = optional(bool, true)<br/><br/>    port_mappings = optional(list(object({<br/>      containerPort = number<br/>      protocol      = optional(string, "tcp")<br/>      name          = optional(string)<br/>    })))<br/><br/>    healthcheck = optional(object({<br/>      command     = list(string)<br/>      interval    = optional(number)<br/>      retries     = optional(number)<br/>      startPeriod = optional(number)<br/>      timeout     = optional(number)<br/>    }))<br/><br/>    entrypoint        = optional(list(string))<br/>    command           = optional(list(string))<br/>    working_directory = optional(string)<br/><br/>    environment = optional(list(object({<br/>      name  = string<br/>      value = string<br/>    })))<br/><br/>    secrets = optional(list(object({<br/>      name      = string<br/>      valueFrom = string<br/>    })))<br/><br/>    log_configuration = optional(object({<br/>      logDriver = string<br/>      options   = optional(map(string))<br/>      secretOptions = optional(list(object({<br/>        name      = string<br/>        valueFrom = string<br/>      })))<br/>    }))<br/><br/>    ulimits = optional(list(object({<br/>      hardLimit = number<br/>      name      = string<br/>      softLimit = number<br/>    })))<br/><br/>    user          = optional(string)<br/>    start_timeout = optional(number)<br/>    stop_timeout  = optional(number)<br/>  }))</pre> | n/a | yes |
| <a name="input_context"></a> [context](#input\_context) | Single object for setting entire context at once.<br/>See description of individual variables for details.<br/>Leave string and numeric variables as `null` to use default value.<br/>Individual variable settings (non-null) override settings in context object,<br/>except for attributes, tags, and additional\_tag\_map, which are merged. | `any` | <pre>{<br/>  "additional_tag_map": {},<br/>  "attributes": [],<br/>  "delimiter": null,<br/>  "descriptor_formats": {},<br/>  "enabled": true,<br/>  "environment": null,<br/>  "id_length_limit": null,<br/>  "label_key_case": null,<br/>  "label_order": [],<br/>  "label_value_case": null,<br/>  "labels_as_tags": [<br/>    "unset"<br/>  ],<br/>  "name": null,<br/>  "namespace": null,<br/>  "regex_replace_chars": null,<br/>  "stage": null,<br/>  "tags": {},<br/>  "tenant": null<br/>}</pre> | no |
| <a name="input_desired_count"></a> [desired\_count](#input\_desired\_count) | Desired number of tasks that need to be running for the service | `number` | `1` | no |
| <a name="input_ecs_cluster_name"></a> [ecs\_cluster\_name](#input\_ecs\_cluster\_name) | Name of the ECS cluster in which the service is deployed | `string` | n/a | yes |
| <a name="input_egress_rules"></a> [egress\_rules](#input\_egress\_rules) | Egress rules for the default security group for the service | <pre>list(object({<br/>    description = string<br/>    from_port   = number<br/>    to_port     = number<br/>    protocol    = optional(string, "-1")<br/><br/>    cidr_blocks      = optional(list(string))<br/>    ipv6_cidr_blocks = optional(list(string))<br/>    prefix_list_ids  = optional(list(string))<br/>    security_groups  = optional(list(string))<br/>    self             = optional(bool)<br/>  }))</pre> | `[]` | no |
| <a name="input_enable_ecs_execute_command"></a> [enable\_ecs\_execute\_command](#input\_enable\_ecs\_execute\_command) | Enables ECS exec to the service and attaches required IAM policy to task role | `bool` | `false` | no |
| <a name="input_execution_role"></a> [execution\_role](#input\_execution\_role) | IAM Role used as the execution role, leave empty to create a new role | <pre>object({<br/>    name = string<br/>    arn  = string<br/>  })</pre> | `null` | no |
| <a name="input_force_new_deployment"></a> [force\_new\_deployment](#input\_force\_new\_deployment) | Whether to force a new deployment of the service. This can be used to update the service with a new task definition | `bool` | `false` | no |
| <a name="input_high_traffic_service"></a> [high\_traffic\_service](#input\_high\_traffic\_service) | Whether the service is a high traffic service: >500 requests/second | `bool` | `false` | no |
| <a name="input_iam_role_path"></a> [iam\_role\_path](#input\_iam\_role\_path) | When set, places the module-created task and execution roles at IAM path `/<service_prefix>/<service_name>/` and drops the `namespace` segment from the role name (the path already encodes the parent scope). Resulting name shape: `<environment>-<stage>-<name>-<roletype>`, e.g. `eu-tst-nhs-mesh-execution`. Required by deploy roles that scope `iam:CreateRole` resources by path. When null, roles keep the full cloudposse-label-prefixed names at the default IAM path. Ignored when task\_role/execution\_role are supplied. | <pre>object({<br/>    service_prefix = optional(string, "services")<br/>    service_name   = string<br/>  })</pre> | `null` | no |
| <a name="input_iam_role_permissions_boundary"></a> [iam\_role\_permissions\_boundary](#input\_iam\_role\_permissions\_boundary) | ARN of the IAM permissions boundary attached to the task and execution roles when the module creates them (ignored when task\_role/execution\_role are supplied). Required by deploy roles that gate iam:CreateRole with an iam:PermissionsBoundary condition. | `string` | `null` | no |
| <a name="input_ingress_rules"></a> [ingress\_rules](#input\_ingress\_rules) | Ingress rules for the default security group for the service | <pre>list(object({<br/>    description = string<br/>    from_port   = number<br/>    to_port     = number<br/>    protocol    = optional(string, "-1")<br/><br/>    cidr_blocks      = optional(list(string))<br/>    ipv6_cidr_blocks = optional(list(string))<br/>    prefix_list_ids  = optional(list(string))<br/>    security_groups  = optional(list(string))<br/>    self             = optional(bool)<br/>  }))</pre> | `[]` | no |
| <a name="input_launch_type"></a> [launch\_type](#input\_launch\_type) | The launch type on which to run your service. Valid values are EC2, FARGATE and EXTERNAL. | `string` | `null` | no |
| <a name="input_load_balancers"></a> [load\_balancers](#input\_load\_balancers) | List of load balancers to attach to the service | <pre>list(object({<br/>    target_group_arn = string<br/>    container_name   = string<br/>    container_port   = number<br/>  }))</pre> | `[]` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the ECS service | `string` | n/a | yes |
| <a name="input_platform_version"></a> [platform\_version](#input\_platform\_version) | Platform version for the ECS service | `string` | `"LATEST"` | no |
| <a name="input_scaling"></a> [scaling](#input\_scaling) | Scaling configuration for the service. Enables scaling | <pre>object({<br/>    min_capacity = number<br/>    max_capacity = number<br/>  })</pre> | `null` | no |
| <a name="input_scaling_scheduled"></a> [scaling\_scheduled](#input\_scaling\_scheduled) | Scheduled scaling policies for the service. Enables Scheduled scaling | <pre>map(object({<br/>    schedule     = string<br/>    timezone     = string<br/>    min_capacity = number<br/>    max_capacity = number<br/>  }))</pre> | `null` | no |
| <a name="input_scaling_target"></a> [scaling\_target](#input\_scaling\_target) | Target tracking scaling policies for the service. Each policy must set exactly one of<br/>`predefined_metric_type` or `customized_metric_specification`.<br/><br/>When using `predefined_metric_type`, the allowed values are<br/>`ECSServiceAverageCPUUtilization`, `ALBRequestCountPerTarget`, and<br/>`ECSServiceAverageMemoryUtilization`. When `predefined_metric_type` is<br/>`ALBRequestCountPerTarget`, `resource_label` must also be set.<br/><br/>AWS documentation:<br/>- Predefined metrics: https://docs.aws.amazon.com/autoscaling/application/APIReference/API_PredefinedMetricSpecification.html<br/>- Customized metrics: https://docs.aws.amazon.com/autoscaling/application/APIReference/API_CustomizedMetricSpecification.html | <pre>map(object({<br/>    predefined_metric_type = optional(string)<br/>    customized_metric_specification = optional(object({<br/>      metric_name = string<br/>      namespace   = string<br/>      statistic   = string<br/>      unit        = optional(string)<br/>      dimensions = optional(list(object({<br/>        name  = string<br/>        value = string<br/>      })))<br/>    }))<br/>    resource_label     = optional(string)<br/>    target_value       = number<br/>    scale_in_cooldown  = optional(number, 300)<br/>    scale_out_cooldown = optional(number, 300)<br/>  }))</pre> | `null` | no |
| <a name="input_security_group_ids"></a> [security\_group\_ids](#input\_security\_group\_ids) | List of additional security groups to attach to the service | `list(string)` | `[]` | no |
| <a name="input_service_connect_configuration"></a> [service\_connect\_configuration](#input\_service\_connect\_configuration) | Service discovery configuration for the service | <pre>object({<br/>    namespace      = optional(string)<br/>    discovery_name = optional(string)<br/>    port_name      = optional(string)<br/>    client_alias = optional(object({<br/>      dns_name = string<br/>      port     = number<br/>    }))<br/>    cloudwatch = optional(object({<br/>      log_group = string<br/>      region    = string<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_service_discovery_dns_namespace_ids"></a> [service\_discovery\_dns\_namespace\_ids](#input\_service\_discovery\_dns\_namespace\_ids) | List of AWS Cloud Map private DNS namespace IDs for automatic service discovery registration.<br/>When provided, the module automatically creates Cloud Map services in these namespaces, enabling<br/>DNS-based service discovery for non-ECS clients (EC2 instances, Lambda, etc.).<br/><br/>The service name is derived from service\_connect\_configuration.client\_alias.dns\_name.<br/>The container name and port are automatically mapped from service\_connect\_configuration.<br/><br/>This provides an automated alternative to manually configuring service\_registries.<br/>Both approaches can be used simultaneously for different discovery scenarios.<br/><br/>Example: ["ns-1234567890abcdef", "ns-0987654321fedcba"] | `list(string)` | `[]` | no |
| <a name="input_service_registries"></a> [service\_registries](#input\_service\_registries) | Configuration for registering the service with AWS Cloud Map for DNS-based service discovery.<br/>This enables traditional DNS queries (A/SRV records) within the VPC, allowing non-ECS clients<br/>(such as EC2 instances, Lambda functions) to discover service endpoints.<br/>Can be used alongside service\_connect\_configuration for hybrid discovery scenarios.<br/><br/>- registry\_arn: ARN of the AWS Cloud Map service registry<br/>- container\_name: (Optional) Container name for SRV records<br/>- container\_port: (Optional) Container port for SRV records | <pre>object({<br/>    registry_arn   = string<br/>    container_name = optional(string)<br/>    container_port = optional(number)<br/>  })</pre> | `null` | no |
| <a name="input_subnets"></a> [subnets](#input\_subnets) | List of Subnet ids in which the Service runs | `list(string)` | n/a | yes |
| <a name="input_task_cpu"></a> [task\_cpu](#input\_task\_cpu) | value in cpu units for the task | `number` | n/a | yes |
| <a name="input_task_memory"></a> [task\_memory](#input\_task\_memory) | value in MiB for the task | `number` | n/a | yes |
| <a name="input_task_role"></a> [task\_role](#input\_task\_role) | IAM Role used as the task role, leave empty to create a new role | <pre>object({<br/>    name = string<br/>    arn  = string<br/>  })</pre> | `null` | no |
| <a name="input_volumes"></a> [volumes](#input\_volumes) | Map of task definition volumes, keyed by volume name. Each entry picks a `type` (`ephemeral`, `efs`, or `s3files`) and provides the matching configuration. Containers reference these volumes by name via `container_definitions[*].mount_points[*].sourceVolume`. See `docs/volumes.md` for guidance on choosing a type and configuring it. | <pre>map(object({<br/>    # Volume type discriminator. Picks which sub-block is consumed and,<br/>    # for `efs` / `s3files`, shapes the auto-attached task-role IAM<br/>    # policy (see `attach_iam_policy`).<br/>    type = string<br/><br/>    # When true (default), the module computes a least-privilege task<br/>    # role IAM policy from the declared volumes and attaches it inline.<br/>    # No-op for `ephemeral` (no IAM needed) and for `efs` with<br/>    # `authorization_config.iam = false` (no IAM credentials are used<br/>    # for the mount, only POSIX + network). Flip to false to manage IAM<br/>    # yourself; the computed JSON stays available via the<br/>    # `volume_iam_policy_json` output.<br/>    attach_iam_policy = optional(bool, true)<br/><br/>    efs = optional(object({<br/>      file_system_id = string<br/>      root_directory = optional(string)<br/>      # Transit encryption is always ENABLED on the rendered EFS volume<br/>      # — no opt-out. The clinical-data posture of services consuming<br/>      # this module makes plaintext NFS a non-starter. The<br/>      # `transit_encryption_port` field lets you customise the encrypted<br/>      # channel's port if needed.<br/>      transit_encryption_port = optional(number)<br/>      # Set when the backing file system is encrypted with a customer<br/>      # managed KMS key. Used to scope the auto-attached KMS statements;<br/>      # leave null for SSE-S3-equivalent default encryption.<br/>      kms_key_arn = optional(string)<br/>      # Authorization config is always emitted on the rendered EFS<br/>      # volume so the secure-by-default `iam = true` actually applies<br/>      # when the consumer doesn't set the block — hence the `{}`<br/>      # default instead of `null`.<br/>      authorization_config = optional(object({<br/>        access_point_id = optional(string)<br/>        # EFS IAM authorization. Default true is more secure than the<br/>        # AWS provider default — task role identity is required at mount<br/>        # time, beyond network + POSIX. Set false for legacy mounts that<br/>        # rely on security groups + POSIX only.<br/>        iam = optional(bool, true)<br/>      }), {})<br/>    }))<br/><br/>    s3files = optional(object({<br/>      # ARN of the Mountpoint-for-S3 access point. The S3 Files mount<br/>      # uses the access point to scope the bucket prefix the task sees.<br/>      access_point_arn = string<br/>      # ARN of the S3 Files file system (backed by the bucket).<br/>      file_system_arn         = string<br/>      root_directory          = optional(string)<br/>      transit_encryption_port = optional(number)<br/>      kms_key_arn             = optional(string)<br/>    }))<br/>  }))</pre> | `{}` | no |
| <a name="input_vpc_id"></a> [vpc\_id](#input\_vpc\_id) | ID of the VPC in which the service is deployed | `string` | n/a | yes |
| <a name="input_xray_container_image"></a> [xray\_container\_image](#input\_xray\_container\_image) | The xray daemon container image | `string` | `"amazon/aws-xray-daemon:3.x"` | no |

### Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_cluster_arn"></a> [cluster\_arn](#output\_cluster\_arn) | The ARN of the ECS cluster |
| <a name="output_cluster_name"></a> [cluster\_name](#output\_cluster\_name) | The name of the ECS cluster |
| <a name="output_label_context"></a> [label\_context](#output\_label\_context) | Context of the label for subsequent use |
| <a name="output_scaling_target"></a> [scaling\_target](#output\_scaling\_target) | The autoscaling target resource - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_target |
| <a name="output_security_group_arn"></a> [security\_group\_arn](#output\_security\_group\_arn) | The ARN of the security group |
| <a name="output_security_group_id"></a> [security\_group\_id](#output\_security\_group\_id) | The ID of the security group |
| <a name="output_service_arn"></a> [service\_arn](#output\_service\_arn) | The ARN of the service |
| <a name="output_service_discovery_client_aliases"></a> [service\_discovery\_client\_aliases](#output\_service\_discovery\_client\_aliases) | The service discovery client aliases for the service |
| <a name="output_service_discovery_internal_url"></a> [service\_discovery\_internal\_url](#output\_service\_discovery\_internal\_url) | Base URL for the service internally |
| <a name="output_service_discovery_name"></a> [service\_discovery\_name](#output\_service\_discovery\_name) | The service discovery name for the service |
| <a name="output_service_execution_role_arn"></a> [service\_execution\_role\_arn](#output\_service\_execution\_role\_arn) | The ARN of the service execution role |
| <a name="output_service_execution_role_id"></a> [service\_execution\_role\_id](#output\_service\_execution\_role\_id) | The ID (equal to Name) of the service execution role |
| <a name="output_service_execution_role_name"></a> [service\_execution\_role\_name](#output\_service\_execution\_role\_name) | The Name (equal to ID) of the service execution role |
| <a name="output_service_id"></a> [service\_id](#output\_service\_id) | The ID of the service |
| <a name="output_service_name"></a> [service\_name](#output\_service\_name) | The name of the service |
| <a name="output_service_task_role_arn"></a> [service\_task\_role\_arn](#output\_service\_task\_role\_arn) | The ARN of the service task role |
| <a name="output_service_task_role_id"></a> [service\_task\_role\_id](#output\_service\_task\_role\_id) | The ID (equal to Name) of the service task role |
| <a name="output_service_task_role_name"></a> [service\_task\_role\_name](#output\_service\_task\_role\_name) | The Name (equal to ID) of the service task role |
| <a name="output_task_definition_arn"></a> [task\_definition\_arn](#output\_task\_definition\_arn) | The ARN of the task definition |
| <a name="output_task_definition_family"></a> [task\_definition\_family](#output\_task\_definition\_family) | The family of the task definition |
| <a name="output_task_definition_id"></a> [task\_definition\_id](#output\_task\_definition\_id) | The ID of the task definition |
| <a name="output_volume_iam_policy_json"></a> [volume\_iam\_policy\_json](#output\_volume\_iam\_policy\_json) | The full least-privilege IAM policy document (JSON) the module computes for the declared `volumes`, covering every contributing volume regardless of `attach_iam_policy`. The module's inline `aws_iam_role_policy.task_volumes` attaches a filtered subset (volumes with `attach_iam_policy = true` only); this output stays the full document so opt-out consumers can attach the JSON to their own role. Null only when no volume contributes statements (ephemeral-only, or EFS without IAM auth). |
<!-- END_TF_DOCS -->
