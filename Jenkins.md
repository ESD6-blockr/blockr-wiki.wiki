<div align="center">
 <img src="https://www.perfecto.io/wp-content/uploads/2017/12/jenkins-and-perfecto.png" width="200px">
</div>

All `blockr` projects use Jenkins as the continuous integration system. The continuous integration or CI for short can be configured by so-called pipelines. These pipelines are defined within `Jenkins` file that lives in the root of the project's repository.

For the `blockr` projects we make use of a shared pipeline library that can be found in this [repeository](https://github.com/ESD6-blockr/blockr-jenkins-lib).

Below is a short example of the `Jenkins` file within a `blockr` project (included comments are not needed):
```groovy
#!groovy

@Library('blockr-jenkins-lib') _    // target the shared library

Map sonarSettings = [               // Optional settings for sonarqube
    key: "blockr-validator",
    source: "src/",
]

tsBuildAndPublish(sonarSettings)    // The pipeline to be executed
```