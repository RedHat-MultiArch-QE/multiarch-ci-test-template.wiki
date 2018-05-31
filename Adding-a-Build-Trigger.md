## Brewhub Build
For a brewhub build (internal to RedHat), you'll want to do the following:
1. Make sure the RedHat CI Jenkins plugin is installed on your Jenkins.
2. Add a `buildTrigger` block in the Jenkinsfile. This is where you'd set the JMS trigger for the brew event that kicks off your build.
```
// TODO Fill out UUID, pkg-name, and relevant-tag
pipelineTriggers(
      [
        [
          $class: 'CIBuildTrigger',
          checks: [],
          overrides: [topic: "Consumer.rh-jenkins-ci-plugin.${UUID}.VirtualTopic.qe.ci.>"],
          providerName: 'Red Hat UMB',
          selector: "name = '${PKG_NAME}' AND CI_TYPE = 'brew-tag' AND tag LIKE '${RELEVANT_TAG}'"
        ]
      ]
),
```