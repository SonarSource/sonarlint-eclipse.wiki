Here are the requirements for SonarLint to work properly.

* Eclipse Platform Requirement: the minimal version of the Eclipse platform that SonarLint supports. If you are not familiar with Eclipse versioning scheme, see [here](https://en.wikipedia.org/wiki/Eclipse_(software)#Releases).
* JVM requirement: the minimal version of the JVM that is used to [run Eclipse](https://wiki.eclipse.org/Eclipse.ini#Specifying_the_JVM).
* Node.js requirement: only for JavaScript analysis
* SonarQube minimal requirement: only if using connected mode. Usually means that the next LTS is also supported.

| SonarLint Version | Eclipse Platform Requirement | JVM Requirement | Node.js Requirement | SonarQube Min Requirement (for connected mode) |
| --- | --- | --- | --- | --- |
| 6.x | 4.6+ (Neon+) | 1.8+ | | 7.9+ |
| 7.x | 4.8+ (Photon+) | 11+ | | 7.9+ |
| 7.4 | 4.8+ (Photon+) | 11+ | 12.22+ | 7.9+ |
| 7.6 | 4.8+ (Photon+) | 11+ | 14.20+ (16+ or 18+ recommended) | 7.9+ |

# Other requirements

* Analysis of Java code requires JDT
* Analysis of C and C++ requires CDT
* Analysis of Cobol requires specific integration provided only by some Cobol IDEs, like [IBM Developer for z Systems (IDz)](https://community.ibm.com/community/user/ibmz-and-linuxone/blogs/blog-entry1/2017/07/07/sonarlint-integration-with-developer-for-zsystems) or [BMC Compuware Topaz Workbench](https://devops.api.bmc.com/guidelines/ispw/ispw_projects.html#setting-up-usage-of-sonar-lint).

Please also note that recent versions of SonarLint and of our analyzers require a JRE 11+ in order to run. To this date, IBM IDz has not yet added support to Java 11 (see a request ticket [here](https://ibm-z-software-portal.ideas.ibm.com/ideas/IDZ-I-1941)). This means that for the moment, you can only run Cobol analysis in IDz by using the following versions of Sonar products:
* SonarQube 8.9 LTS
* SonarLint for Eclipse v6.2 (download link [here](https://github.com/SonarSource/sonarlint-eclipse/releases/tag/6.2.0.37299))
