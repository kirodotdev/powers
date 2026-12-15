# SOP: Per-Task Networking

## Purpose

This SOP defines how you, the agent, help users set the network for individual workflow tasks in a VPC run, using the `omicsConfigurationName` and `omicsNetworkingMode` task directives. With these directives, different tasks in the same run can use different configurations, or run in `RESTRICTED` mode without VPC access.

## Trigger Conditions

Follow this SOP WHEN:
- User wants only some tasks of a run to have VPC or internet access.
- User wants different tasks to use different configurations (for example, one task reaches a license server, another downloads public data).
- User wants to keep a task off the VPC and the internet in a VPC run.
- User mentions `omicsConfigurationName`, `omicsNetworkingMode`, or `omics:UseConfiguration`.
- A run fails because a task's network settings are invalid, or because the run role can't use a configuration that a task names.

DO NOT follow this SOP WHEN:
- Every task can use the same network — use the [VPC Connected Workflow Runs SOP](./vpc-connected-workflow-runs.md) and set the configuration on the run.
- User wants to create or delete a configuration — use the [HealthOmics Configuration Management SOP](./healthomics-configuration.md).
- User wants to set up a VPC, subnets, or NAT gateways from scratch — use the [VPC Setup SOP](./vpc-setup.md).

## Key Concepts

- **`omicsConfigurationName`** — The name of an `ACTIVE` configuration in the user's account. The task uses that configuration's VPC settings.
- **`omicsNetworkingMode`** — `VPC` or `RESTRICTED`, not case-sensitive. `RESTRICTED` gives the task no VPC, internet or cross-Region access; in-Region S3 and ECR access still works, as in a `RESTRICTED` run.
- **How a task's network is chosen** — Directives apply only when the run uses `networkingMode: VPC`. On a `RESTRICTED` run, they're ignored. A task with no directive uses the run's configuration, or runs `RESTRICTED` if the run has none.
- **`omics:UseConfiguration`** — The IAM action that lets a run use a configuration that a task names.

## Procedure

### Step 1: Pick the Configurations

1. Call `ListAHOConfigurations` and `GetAHOConfiguration` to confirm each configuration a task will name is `ACTIVE` and has `runConfigurations.vpcConfig`.
2. IF a configuration is missing, follow the [HealthOmics Configuration Management SOP](./healthomics-configuration.md) to create it.

### Step 2: Add the Directives to the Workflow Definition

Add the directives to each task that needs a network other than the run's. Use the syntax for the workflow language:

- **Nextflow (v23.10 and later)** — process directives:

  ```groovy
  process myTask {
      omicsConfigurationName 'my-config'
      omicsNetworkingMode 'VPC'
      script:
      """
      your-command-here
      """
  }

  process offlineTask {
      omicsNetworkingMode 'RESTRICTED'
      script:
      """
      your-command-here
      """
  }
  ```

  In a Nextflow config file, assign with `=`, at the top level of the `process` scope or inside a `withName` or `withLabel` selector. Normal Nextflow directive precedence applies:

  ```groovy
  process {
      withLabel: 'my_label' {
          omicsConfigurationName = 'my-config'
      }
      withName: 'offlineTask' {
          omicsNetworkingMode = 'RESTRICTED'
      }
  }
  ```

- **WDL** — `runtime` attributes. Values can be expressions, such as a `String` input of the task. IF an optional input has no value, the directive is treated as not set.

  ```wdl
  runtime {
      omicsConfigurationName: "my-config"
      omicsNetworkingMode: "VPC"
  }
  ```

- **CWL** — `ResourceRequirement` fields, under `requirements` or `hints`. Prefer `hints` for portability. Requirements override hints, and the most specific level of the workflow takes precedence. Values can be CWL expressions; IF an input has no value, the directive is treated as not set.

  ```yaml
  hints:
    ResourceRequirement:
      omicsConfigurationName: my-config
      omicsNetworkingMode: VPC
  ```

IF you change directives in a deployed workflow, create a new workflow version. See the [Workflow Versioning SOP](./workflow-versioning.md).

### Step 3: Allow `omics:UseConfiguration`

The run's service role, and the run's session policy if one is used, MUST allow `omics:UseConfiguration` on every configuration that a task names:

```json
{
  "Effect": "Allow",
  "Action": "omics:UseConfiguration",
  "Resource": "arn:aws:omics:<REGION>:<ACCOUNT_ID>:configuration/my-config"
}
```

Use `configuration/*` to allow every configuration in the account. For session policies, see the [Session Policies doc](./session-policy.md).

### Step 4: Start the Run

The service accepts `networkingMode: VPC` without a run-level configuration WHEN the tasks name their own configurations. IF the run has a configuration, tasks with no directive use it.

1. IF tasks with no directive should use a run-level configuration, call `StartAHORun` with `networking_mode` set to `VPC` and `configuration_name`, plus the standard run parameters from `.healthomics/config.toml`.
2. IF the run should have no run-level configuration, use the AWS CLI, because the `StartAHORun` MCP tool requires `configuration_name` when `networking_mode` is `VPC`:

   ```bash
   aws omics start-run \
     --workflow-id <WORKFLOW_ID> \
     --role-arn <ROLE_ARN> \
     --output-uri <OUTPUT_URI> \
     --networking-mode VPC \
     --parameters file://params.json
   ```

   Tasks with no directive then run `RESTRICTED`.
3. Batch runs follow the same rules. The `StartAHORunBatch` MCP tool also requires `configuration_name` with `VPC`; use `aws omics start-run-batch` to omit it. See the [Batch Runs SOP](./batch-runs.md).

### Step 5: Verify Each Task's Network

1. Run `aws omics get-run-task --id <RUN_ID> --task-id <TASK_ID>` (the `GetAHORunTask` MCP tool does not return these fields). The response includes the task's `networkingMode` and `configuration`.
2. Confirm each task got the expected network. IF not, check the directives and the precedence rules in Key Concepts.

## Failure Handling

- **Task sets `VPC` with no configuration** — The run fails when a task sets `omicsNetworkingMode` to `VPC` and neither the task nor the run names a configuration. Add `omicsConfigurationName` to the task, or set `configuration_name` on the run.
- **Task names a configuration together with `RESTRICTED`** — The run fails. Remove one of the two directives.
- **Run role can't use the configuration** — The run fails with a message that the run role is not authorized to use the configuration. Add `omics:UseConfiguration` on that configuration to the service role, and to the session policy if one is used (Step 3).
- **Directives seem ignored** — Confirm the run uses `networkingMode: VPC`. Directives are ignored on `RESTRICTED` runs.
- **Connectivity failures inside a task** — See the VPC section of the [Troubleshooting SOP](./troubleshooting.md).

## Limitations and Considerations

- **Configuration must be `ACTIVE`** — Every configuration that a task names must be `ACTIVE` and have VPC settings.
- **Deleting configurations** — A configuration that active runs use, including through task directives, can't be deleted until those runs finish.
- **`EXPRESS` run mode** — `EXPRESS` works only with `RESTRICTED` networking.
- **Call caching** — Tasks that reach dynamic external resources should opt out of call caching, as described in the [VPC Connected Workflow Runs SOP](./vpc-connected-workflow-runs.md#call-caching-considerations).
