### Development on the responder

WIP

### General Debugging

1. Install node-inspector  
  `$ npm install -g node-inspector`
2. Start the server  
  `$ node-debug server.js`  
  (Optionally you can also run the server in test mode: `$ NODE_ENV=test node-debug server.js`)

### Debugging Mocha Tests

1. Install node-inspector  
  `$ npm install -g node-inspector`
2. Start mocha test with `--debug-brk` flag. Command taken from Makefile.  
  `$ NODE_ENV=test ./node_modules/.bin/mocha --reporter spec test/_init.test.js --debug-brk`
3. Start node-inspector in a separate shell  
  `$ node-inspector`
4. Direct web browser to: `http://localhost:8080/debug?port=5858`