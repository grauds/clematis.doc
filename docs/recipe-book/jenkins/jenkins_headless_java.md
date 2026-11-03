---
tags:
  - junit
  - jenkins
---
# Running Headless Java

Install **Xvbf** plugin for Jenkins: [https://plugins.jenkins.io/xvfb/](https://plugins.jenkins.io/xvfb/)

:::info
Xvfb − virtual framebuffer X server for X Version 11.
More information: 
[https://xorg.freedesktop.org/archive/current/doc/man/man1/Xvfb.1.xhtml](https://xorg.freedesktop.org/archive/current/doc/man/man1/Xvfb.1.xhtml)
:::

Install Xvfb in the host headless environment:
```bash
sudo apt-get update && sudo apt-get install -y xvfb
```

Wrap the Gradle build step with Xvfb:
```jenkins title="Jenkinsfile"
stage('Gradle Build') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'artifactory-admin-token',
                                         passwordVariable: 'ARTIFACTORY_PASSWORD',
                                         usernameVariable: 'ARTIFACTORY_USER')]) {
            withEnv(['USE_ARTIFACTORY=true']) {
                wrap([$class: 'Xvfb', autoDisplayName: true]) {
                    sh './gradlew clean build'
                }
            }
        }
    }
}
```