### Adding a Build Trigger
1. First you'll want to uncomment the `buildTrigger` block in the Jenkinsfile. 
2. This is where you'd set the JMS trigger for the brew event that kicks off your build. In upstream tests, this would be replaced by a Github PR trigger.
```
// TODO Fill out pkg-name and relevant-tag
selector: 'name = \'pkg-name\' AND CI_TYPE = \'brew-tag\' AND tag LIKE \'relevant-tag\''
