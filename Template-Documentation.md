# Template Documentation
### Parameters
When kicking off the test, there are 2 key parameters.
- `ARCHES` - The build architecture you want provisioned
- `TARGET_NODE` - this is the node the test runs from by default. This could be a static slave, but it defaults to master.

### Running the Test Body
As declared above, you have the option to run your test body directly on the provisioned slave. If so, you would fill in your test body here.
```
if (params.CONNECT_AS_SLAVE) {
  node(provisionedNode) {
    // TODO Insert test code to run directly on provisioned node here
  }         
}
```
Otherwise, the test will be run from the target node. You can override the body here.
```
else {
  // TODO Insert test code to connect and test the provisioned node from your static slave here
}
```
## Additional Configurations
### Adding a Build Trigger
This is where you'd set the JMS trigger for the brew event that kicks off your build. In upstream tests, this would be replaced by a Github PR trigger.
```
// TODO Fill out pkg-name and relevant-tag
selector: 'name = \'pkg-name\' AND CI_TYPE = \'brew-tag\' AND tag LIKE \'relevant-tag\''
