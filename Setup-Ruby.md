# Setup OpenCov with Ruby / Rails

1. Follow the instructions to setup [Coveralls](https://coveralls.zendesk.com/hc/en-us/articles/201769485-Ruby-Rails)
2. Export the following variables
    * `COVERALLS_REPO_TOKEN`: This is the token from the OpenCov project page. It should be kept secret, so use your CI environment when possible.
    * `COVERALLS_ENDPOINT`: This is the endpoint of your OpenCov installation.
    * `GIT_BRANCH` (optional): This is the branch for the current build. A smart default will be use if you do not provide it.