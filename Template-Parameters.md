The test template exposes much of its configuration through the test parameters.

## Parameter List
### ARCHES
* _Available Since_: `v1.2.1`
* _Default Value_: `x86_64,ppc64le`
* _Description_: `A comma separated list of architectures to run the test on.`
* _Required_: `true`
* _Type_: `ValidatingStringParameterDefinition`
* _Valid Values_: `x86_64`, `ppc64le`, `aarch64`, `s390x`
* _Validation Regex_: `^(?:x86_64|ppc64le|aarch64|s390x)(?:,\\s*(?:x86_64|ppc64le|aarch64|s390x))*$`

### LIBRARIES_REPO
* _Available Since_: `v0.3`
* _Default Value_: `https://github.com/RedHat-MultiArch-QE/multiarch-ci-libraries`
* _Description_: `Repo for shared libraries`
* _Required_: `true`
* _Type_: `String`

### LIBRARIES_REF
* _Available Since_: `v0.3`
* _Default Value_: `v0.2`
* _Description_: `Git reference to the branch or tag of shared libraries.`
* _Required_: `true`
* _Type_: `String`

### TEST_REPO
* _Available Since_: `v0.3`
* _Default Value_: `''`
* _Description_: `Repo for tests to run. If left blank, the current repo is assumed (*note* this default will only work for multibranch pipelines).`
* _Required_: `false`
* _Type_: `String`

### TEST_REF
* _Available Since_: `v0.3`
* _Default Value_: `''`
* _Description_: `Git reference to the branch or tag of the tests repo.`
* _Required_: `false`
* _Type_: `String`

### TEST_DIR
* _Available Since_: `v0.3`
* _Default Value_: `tests`
* _Description_: `Directory containing tests to run. Should at least one of the follow: an ansible-playbooks directory containing one or more test directories each of which having a playbook.yml, a scripts directory containing one or more test directories each of which having a run-test.sh.`
* _Required_: `true`
* _Type_: `String`

### CI_MESSAGE
* _Available Since_: `v0.3`
* _Default Value_: `''`
* _Description_: `Contains the CI_MESSAGE for a message bus triggered build.'
* _Required_: `false`
* _Type_: `String`

## Deprecated
Several parameters where deprecated in v1.0 in favor of simplifying the template. See [[Configuring Secrets, Keytabs, and Keys|Configuring Secrets, Keytabs, and Keys]] for more details.

### SSHPRIVKEYCREDENTIALID
* _Available In Versions_: `v0.3`
* _Default Value_: `SSHPRIVKEY`
* _Description_: `SSH private key Jenkins credential ID for Beaker/SSH operations.`
* _Required_: `true`
* _Type_: `String`

### SSHPUBKEYCREDENTIALID
* _Available In Versions_: `v0.3`
* _Default Value_: `SSHPUBKEY`
* _Description_: `SSH public key Jenkins credential ID for Beaker/SSH operations.`
* _Required_: `true`
* _Type_: `String`

### KEYTABID
* _Available In Versions_: `v0.3`
* _Default Value_: `KEYTAB`
* _Description_: `Kerberos keytab file Jenkins credential ID for Beaker/SSH operations.`
* _Required_: `true`
* _Type_: `String`

### JENKINSSLAVECREDENTIALID
* _Available In Versions_: `v0.3`
* _Default Value_: `JENKINS_SLAVE_CREDENTIALS`
* _Description_: `Jenkins slave credential ID for connecting slaves using cinch via JSwarm.`
* _Required_: `true` unless runOnSlave is set to false in ProvisioningConfig
* _Type_: `String`

### ARCHES
* _Available In Versions_: `v0.3`-`v1.2.0`
* _Default Value_: `x86_64,ppc64le`
* _Description_: `A comma separated list of architectures to run the test on.`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `x86_64`, `ppc64le`, `aarch64`, `s390x`

