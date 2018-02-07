# Provisioning Config
The provisioning config file allows the user to override the defaults used by the provisioner to get machines. Some of these are expected to be overwritten, since they are mandatory for the provisioner environment to be set up properly. Others are completely options.

## Getting a Overwritable ProvisioningConfig
You can get the config from through the `TestUtils` object, as shown below.
```
def config = TestUtils.getProvisioningConfig(this)
```
For here, you can overwrite the variable as follows.
```
config.variableName = variableValue
```

A few of these variables have an _Overwrites Default_ variable that can be used to change the default at runtime. This is most commonly done through the `params` object, which is exposed to the job via the build parameters. Others you can overwrite using the `env` object, which can be added in the Jenkins `configure` settings.

## Configurable Variables
### version
* _Available Since_: `v0.2`
* _Default Value_: `v0.2`
* _Description_: `Provisioner version`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `v0.2`

### cloudName
* _Available Since_: `v0.2`
* _Default Value_: `openshift`
* _Description_: `Jenkins kubernetes cloud name`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `openshift`, '*'

### jobgroup
* _Available Since_: `v0.2`
* _Default Value_: `multiarch-qe`
* _Description_: `Job group for Beaker provisioning.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `multiarch-qe`, `*`

### hostrequires
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Host requirements to pass to linchpin`
* _Overwrites Default_: ``
* _Required_: `false`
* _Type_: `List<HashMap>`
* _Valid Values_: `[]`

### tenant
* _Available Since_: `v0.2`
* _Default Value_: `redhat-multiarch-qe`
* _Description_: `name of Openshift tenant to pull provisioning image from.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `redhat-multiarch-qe`, `*`

### dockerUrl
* _Available Since_: `v0.2`
* _Default Value_: `172.30.1.1:5000`
* _Description_: `docker url to pull provisioning image from.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `172.30.1.1:5000`, `[hostname]:[port]`

### provisioningImage
* _Available Since_: `v0.2`
* _Default Value_: `provisioner`
* _Description_: `name of provisioning image. Can include tag name.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `provisioner`, `*`

### provisioningRepoUrl
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Provisioning repo url`
* _Overwrites Default_: ``
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `HTTP(S) URL`, `null`

### provisioningRepoRef
* _Available Since_: `v0.2`
* _Default Value_: `null`
* _Description_: `Provisioning repo ref`
* _Overwrites Default_: ``
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `*`

### provisioningWorkspaceDir
* _Available Since_: `v0.2`
* _Default Value_: `workspace`
* _Description_: `Provisioning workspace location (needed for Linchpin). This can reference a relative path in the above repo or it can reference a relative path that already exists in the current directory`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `*`

### krbPrincipal
* _Available Since_: `v0.2`
* _Default Value_: `jenkins/multiarch-qe-jenkins.rhev-ci-vms.eng.rdu2.redhat.com`
* _Description_: `Kerberos principal for Beaker authentication.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `Kerberos Principal`

### keytabCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `KEYTAB`
* _Description_: `ID of Jenkins credential for keytab needed for Beaker authentication.`
* _Overwrites Default_: `params.KEYTABCREDENTIALID`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `*`

### sshPrivKeyCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `SSHPRIVKEY`
* _Description_: `ID of Jenkins credential for SSH private key to will be copied to provisioned resource. *** This must be the same as what was added to Beaker ***`
* _Overwrites Default_: `params.SSHPRIVKEYCREDENTIALID`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `*`

### sshPubKeyCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `SSHPUBKEY`
* _Description_: `ID of Jenkins credential for SSH public key to will be copied to provisioned resource *** This must be the same as what was added to Beaker ***`
* _Overwrites Default_: `params.SSHPUBKEYCREDENTIALID`
* _Required_: `true`
* _Type_: `String`
* _Valid Values_: `*`

### jenkinsSlaveCredentialId
* _Available Since_: `v0.2`
* _Default Value_: `JENKINS_SLAVE_CREDENTIALS`
* _Description_: `ID of the Jenkins credential for the username and password used by cinch to connect the provisioned host to the Jenkins master`
* _Overwrites Default_: `params.JENKINSSLAVECREDENTIALID`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `*`


### jenkinsMasterUrl
* _Available Since_: `v0.2`
* _Default Value_: `''`
* _Description_: `URL of the Jenkins master that cinch will use to connect the provisioned host as a slave.`
* _Overwrites Default_: `env.JENKINS_MASTER_URL`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `*`

### jswarmExtraArgs
* _Available Since_: `v0.2`
* _Default Value_: `''`
* _Description_: `Extra arguments passed to the jswarm call. Allows for the connection to be tunneled in the case of an OpenShift hosted Jenkins.`
* _Overwrites Default_: `env.JSWARM_EXTRA_ARGS`
* _Required_: `false`
* _Type_: `String`
* _Valid Values_: `*`

### runOnSlave
* _Available Since_: `v0.2`
* _Default Value_: `true`
* _Description_: `Whether the closure should be run on directly on the provisioned host.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`

### installAnsible
* _Available Since_: `v0.2`
* _Default Value_: `true`
* _Description_: `Whether Ansible should be installed on the provisioned host.`
* _Overwrites Default_: ``
* _Required_: `true`
* _Type_: `Boolean`
* _Valid Values_: `true`, `false`