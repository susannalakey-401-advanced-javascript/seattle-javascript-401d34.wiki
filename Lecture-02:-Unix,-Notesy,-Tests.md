### Anatomy of a Unix Command
- Think of a Unix command as a function that takes arguments:
```
cd /Users/susanna
```
In this command, `cd` is the name of the program, `/Users/susanna` is the argument

```
mkdir -p /Users/susanna/code_fellows/myproject
```
Here the `-p` is a *flag*.  Everything after that command is a parameter, but her the `-p` flag specifies a particular behavior.

#### Flags with Parameters
Image we had a Node server that runs on default Port=3000, but imagine that our server had a function where we could change that port number. Accomplished like this in Unix:
```
node server.js
```
to run bare server with no customization, but:
```
node --port=3001 server.js
```
The `--port=3001` is telling `node` to override the default port. This is called a *parameter*.

### Notesy
```
notesy -a add -p "hello world"
```
`-a` and `-p` are flags which are followed by parameters. `-a` stands for action and `-p` stands for payload.

How do we use this with minimist?
Minimist is a library for node.js that simplifies the parsing for us. IT means we don't have to go deep into the mechanics of what the user typed and try to figure out what it was they actually did. Minimist gives it to us as a JS Object.
```
notesy -a add -p "Hello World"
```
minimist will change this to:
```
{ a: 'add', p: 'Hello World' }
```

The above is one way to write notesy. Here's another:
```
notesy -a "Hello World"
//or
notesy -add 'Hello WOrld'
```
The function of `-a` is "add". When parsed with minimist we get:
```javascript
{ a: 'Hello World' }
or
{ add: 'Hello World' }
```
The logic would work something like this:

```javascript
function Input() {
let args = minimist(process.argv.slice(2));
}
Input.prototype.parseInput = function(args) {
  let possibleArgs = {
    a: 'add',
    add: 'add'
  }
  let allArgs = Object.keys(args)
// will give ['_', 'a']
  let filtered = allArguments.filter(arg => possibleArgs[arg])[0]
  }
  return {
    action: possibleArguments[keyOfArgument]
    payload: args[keyOfArgument]

 }
}
```

### Tests
- A test in jest is composed of:
    - `it()` function: expresses a block of expectations for whether a pass should test or not, comprised of `expect()` functions
    - `expect()` functions: express specific expectations

```javascript
describe('Addition functions', () => {
  it('2 + 2 should equal 4', () => {
    expect(2 + 2).not.toEqual(5);
  }
}
```

- You generally want a test for every method on an object.
