# Host Requirements
The test template try to make it easy to specify host requirements, by exposing them to the user in multiple ways. If you're familiar with linchpin topologies, you could go ahead and edit the topology file to specify your requests in the "hostrequires" block the same way you would do so using beaker xml. However, for simplicity, this is also configurable by passing in a hostrequires specification directly into the [ProvisioningConfig's](https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki/Provisioning-Configuration) hostrequires variable.

## Examples
These examples demonstrate how to modify provisioning configuration. This assumes that you've gotten the config object using the directions shown in the [CI Libraries Documentation](https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries/wiki/Provisioning-Configuration#getting-a-overwritable-provisioningconfig).

### Requesting a Specific Host
You can request a specific host by setting the following:
```
config.hostrequires = [[ tag: "hostname", op: "=", value: "name-of-host" ]]
```

### Requesting a System Pool
You can request a specific host by setting the following:
```
config.hostrequires = [[ tag: "pool", op: "=", value: "name-of-pool" ]]
```

### Requesting a Bare Metal Server
You can request a specific host by setting the following:
```
config.hostrequires = [[ tag: "hypervisor", op: "=", value: "" ]]
```

### Combining Specifications
You can even combine specifications by separating the inner structures with commas. For example, this would provision a bare metal host in pool "name-of-pool".
```
config.hostrequires = [[ tag: "pool", op: "=", value: "name-of-pool" ], [ tag: "hypervisor", op: "=", value: "" ]]
```