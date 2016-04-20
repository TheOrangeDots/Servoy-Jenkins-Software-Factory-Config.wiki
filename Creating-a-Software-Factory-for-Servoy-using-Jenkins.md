
This page assumes the steps under [Install Jenkins](install Jenkins) have been performed

# Post installation steps for a Servoy Software Factory
### Install Servoy Developer
To export Servoy solutions and/or run UnitTests, a Servoy Developer installation is required. The build configuration contained in this repository assumes Servoy Developer is installed in C:/Servoy. If Servoy Developer is installed in another location, this needs to be specified when configuring the Jenkins Job, by setting the `servoy.install.dir` in the Properties setting of the Invoke Ant Build step.

### Modify servoy.properties
After installing Servoy Developer, the `servoy.properties` file location in `{Servoy Developer install location}/application_server` needs to be modified slightly. Open the file in a text editor and:

1. Change the root log level from WARN to INFO to get more useful log information
```
log4j.rootCategory=INFO, file, stdout
```
1. Update/add entries for specific loggers to WARN to prevent too much log being generated:
```
log4j.logger.com.servoy.j2db.util.Debug=WARN
log4j.logger.org.apache.wicket=WARN
log4j.logger.org.hibernate=WARN
log4j.logger.org.quartz=WARN
log4j.logger.wicket=WARN
```
1. Update the log file location entry to allow dynamic logfile location and naming
```
log4j.appender.file.File=${test.log.location}
```

### ANT + ANT Contrib

### Alter CSP setting
As of version 1.641 Jenkins comes with a [very strict Content Security Policy](https://wiki.jenkins-ci.org/display/JENKINS/Configuring+Content+Security+Policy) (CSP), which causes issues with some of the plugins used by the Servoy Software Factory. In order for the plugins properly, the CSP setting needs to be made less strict.

The CSP setting can be altered by by setting the system property `hudson.model.DirectoryBrowserSupport.CSP`. By setting it to "" it disabled the entire CSP mechanism.

TOMCAT WAR deployment > add setenv.bat/sh to {Tomcat install}/bin folder with following content: set "JAVA_OPTS=%JAVA_OPTS% -Dhudson.model.DirectoryBrowserSupport.CSP=\"\""

Jenkins stand-alone install: modify {Jenkins install}/jenkins.xml > arguments node: add '-Dhudson.model.DirectoryBrowserSupport.CSP=""' like 
<arguments>-Xrs -Xmx1280m -Dhudson.lifecycle=hudson.lifecycle.WindowsServiceLifecycle -Dhudson.model.DirectoryBrowserSupport.CSP="" -jar "%BASE%\jenkins.war" --httpPort=9001</arguments>

### Additional plugins to install
##### HTML Publisher
##### Cobertura

### Install NodeJS + Plato, Istanbul, node-uuid and request
Several parts of the Servoy Software Factory use [NodeJS](https://nodejs.org) to perform tasks. If NodeJS is not yet installed on the machine that runs Jenkins, [download](https://nodejs.org/en/download/) and install NodeJS first.

The Servoy software Factory uses the following NodeJs modules

| Module | Used for |
| --- | --- |
| [Plato](https://github.com/es-analysis/plato) | Code Analysis reporting |
| [Istanbul](https://github.com/gotwarlost/istanbul) | Code Coverage reporting |
| [request](https://github.com/request/request) | Uploading Servoy solutions to (remote) Servoy Application Servers |
| [node-uuid](https://github.com/broofa/node-uuid) | Generating UUID in post-processing of Code Coverage instrumentation |

These dependencies can be installed using [NPM](https://www.npmjs.com/) (which comes bundled with NodeJS). The Servoy Software Factory currently requires some of the modules to be installed globally while others need to be installed locally. The code snippet below will install the modules accordingly, if run from a command line in the correct directory.

```
npm install plato istanbul - g
npm install request node-uuid
```

### Update Plato ESLint version
At the time of writing, the Plato module has not received proper updates for a while. Due to this, it is pointing to older version of some of its dependencies. For the ESLint dependency of Plato this causes an issue. Therefor, it is required to update the required version of this dependency. 

Steps to update the ESLint dependancy:

1. First locate where the Plato module is located by executing `npm ls plato -g` in a command window
1. Open the file `{Plato location}/node_modules/plato/package.json` in a text editor
1. Locate the `"dependencies" > "eslint"` entry. If the value of the entry is NOT `"^0.7.4"`, the ESLint version most likely has been updated in Plato since this writing. NO FURTHER STEPS REQUIRED
1. Update the value from `"^0.7.4"` to `"^2.8.0"`
1. Save the changes made to the file
1. Execute `npm update eslint -g --depth=2` in the command window