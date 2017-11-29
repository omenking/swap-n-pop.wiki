### Why Am I here?

You were sent here from github issues, because the ticket was thought important enough to require test code.

### How do I write test code?

all our test code lives under `/spec`

**Unit tests** are named generally after the file they are testing with the same directory structure.

eg. 

* `src/renderer/components/panel.js`
* `spec/src/renderer/components/panel_spec.js`

**Integration tests** generally live at the root of `/src/renderer`. So you'll see ones such as `online_spec.js` and `update_spec.js`


### What are we using?

* We are using `mocha` (we might be moving to jest)
* We use `shoulda` matchers via `chia`
* We mock objects using `sinon`
