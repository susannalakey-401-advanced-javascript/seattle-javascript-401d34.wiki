* npm login
  - put in username and password
* In your package.json
```
"bin":
  "notesy": "index.js" //or wherever your input is first entering
```
// now you can invoke the program as notesy in the CLI
* Now at the top of index.js put: #!usr/bin/env/ node
* put this as your name in package.json @slakey/notesy
* npm i -g @slakey/notesy
* ACP to github
* npm publish
* npm install -g @slakey/notesy

If it complains about it being private:
npm publish --access public
