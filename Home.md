## Building

Changes to branches and contributions will be built and tested using [AppVeyor](https://ci.appveyor.com/project/myob-developers/accountright-live-api-net-sdk)

## Quality

At the end of a successful build on one of the main branches (i.e. not pull requests) the code is analysed using Sonar and the results pushed to [SonarQube](https://sonarqube.com/overview?id=myob-sdk) for viewing; additionally the coverage is also pushed to [coveralls.io](https://coveralls.io/github/MYOB-Technology/AccountRight_Live_API_.Net_SDK)

## Publishing

Publishing to [Nuget](http://nuget.org/packages/MYOB.AccountRight.API.SDK) is done via the [AppVeyor](https://ci.appveyor.com/project/sawilde/accountright-live-api-net-sdk) build system.

To publish release-candidate create and merge from `master` to `candidate` branches.

To publish release create and merge from `master` to `release` branches.
