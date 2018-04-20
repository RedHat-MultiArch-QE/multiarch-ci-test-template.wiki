Under the hood, the test template simply passes a topology file to beaker for provisioning.

If beaker is timing out, you can simply update the following options in `workspace/topologies/jenkins-slave.yml`:
```
# options to configure amount of time spent polling beaker:
# 60 attempts with 60 seconds wait time between them,
# provisioning timeout is roughly 3600 seconds
max_attempts: 60
attempt_wait_time: 60
# option to set cancellation message if linchpin cancels provisioning
cancel_message: Job cancelled on account of rain
```

If any of these are missing, you can simply add them so that your topology resembles this structure:
```
---
topology_name: "bkr-new"
resource_groups:
  - resource_group_name: "bkr-new"
    resource_group_type: beaker
    resource_definitions:
      - role: bkr_server
        job_group: ci-ops-central
        # option to set job whiteboard message
        whiteboard: Provisioned with linchpin
        # options to configure amount of time spent polling beaker:
        # 60 attempts with 60 seconds wait time between them,
        # provisioning timeout is roughly 3600 seconds
        max_attempts: 60
        attempt_wait_time: 60
        # option to set cancellation message if linchpin cancels provisioning
        cancel_message: Job cancelled on account of rain
        recipesets:
          - distro: RHEL-6.5
            arch: x86_64
            hostrequires:
              - tag: processors
                op: ">="
                value: 4
              - tag: device
                op: "="
                type: "network"
            count: 1
```