
# SDKSampleCode[[Documentation](https://docs.google.com/document/d/1ByY8jCDN6e2s2A3IFHWlU_ur-wFMTBgAw3_7qpAKHbg/edit#heading=h.razemzadmvvm)]
1. Put the **InsightfinderSDK-1.1.jar** file under the project directory
2. Add dependency into the **pom.xml**
  ```xml
  <dependency>
    <groupId>com.Insightfinder</groupId>
    <artifactId>InsightfinderSDK</artifactId>
    <version>1.1</version>
  </dependency>
  ```
3. Then build: **mvn org.apache.maven.plugins:maven-install-plugin:2.5.2:install-file -Dfile=InsightfinderSDK-1.1.jar**

## Gitleaks setup

To help prevent secrets from being committed, developers can install Gitleaks locally and enable the repository hooks:

* Install Gitleaks. On macOS, Homebrew is a common option: `brew install gitleaks`. On Linux, users can install it using the package manager or download a release binary from the official project page at [https://github.com/gitleaks/gitleaks/releases](https://github.com/gitleaks/gitleaks/releases).
* If needed, install pre-commit. The official installation guide is available at [https://pre-commit.com/](https://pre-commit.com/). Common options include `pipx install pre-commit`, `brew install pre-commit`, or the package manager approach described there.
* Enable the hooks in this repository: `pre-commit install`
* To keep the hook definitions current, you can also run `pre-commit autoupdate` periodically.

This will run the Gitleaks checks automatically before each commit.
