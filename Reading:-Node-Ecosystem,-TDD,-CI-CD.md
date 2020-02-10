Test Driven Development (TDD):
TDD is important because it can help speed up the development of a project, validate that code is functioning properly, and help developers understand their goals.
- Step 1:
    - Plan the code that needs to be written.
    - Write tests that run your code and check for the behaviors you want.
    - At this point they should fail and appear red.
- Step 2:
    - Write your code so that it will pass your tests. It doesn't need to be perfect yet.
    - If your code is successful, you will pass your tests and appear green.
- Step 3:
    - Refactor your code for speed, memory optimization, and readability.
- Continuous Integration
    - The process of regularly merging individually developed features of code into a shared repository as soon as they are made.
- Continuous Delivery
    - Deploying software in short cycles ensuring that the software is ready for deployment.
- Github Actions
    - A CI service that is provided through github.
    - It is configured via a .yml file in a folder name .github/workspaces
    - An example of what a github action looks like is as follows:
```
name: Node CI

on: [push,pull_request]

jobs:
  build:

    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [10.x]

    steps:
    - uses: actions/checkout@v1
    - name: Use Node.js $
      uses: actions/setup-node@v1
      with:
        node-version: $
    - name: npm install, build, and test
      run: |
        npm ci
        npm run build --if-present
        npm test
      env:
        CI: true
```

Source: Canvas Read: Class 01
