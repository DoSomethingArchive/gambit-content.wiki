(How exactly development for this should go forward is still a work in progress.)

REST endpoints get setup in `ds-mdata-server.js`. The methods to handle those requests though should be encapsulated in a separate module.

For now, each new campaign gets its own module. But I can imagine this decision changing in like... 2 weeks.

### Testing
Install expresso:
`$ npm install expresso -g`

An example for running a single test:
`expresso pregnancytext/test/babysitter-api.test.js`