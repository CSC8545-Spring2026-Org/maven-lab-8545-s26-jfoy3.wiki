# Advanced Maven Lab

## Part 1 - Use Checkstyle via Maven
* Checkstyle is configured in properties section of the pom.xml
* the configuration file is located in /src/main/resources/checkstyle-config-studio.xml


**Checkstyle Goals**
* checkstyle:checkstyle - ran and the build was successful but got 3 warnings
* checkstyle:check - ran and listed out what the 3 Checkstyle violations were. 
* if checkstyle.failOnValidation is set to true - the build fails. If set to false the build is successful but listed out the warnings and violations.
* The results are stored in target\reports\checkstyle.html

**Checkstyle Violations from report:**
* EmptyBlock: Must have at least one statement. Line 27
* EmptyBlock: Must have at least one statement. Line 30
* EmptyStatement: Empty statement. line 37


## Part 2 - Maven Site
**Sections of index.html**
* project information, dependencies, about, plugin management, plugins, summary, project reports which has the Checkstyle Report we just generated. 
* Results in Reports: 
* * Checkstyle Report listed the checkstyle violations from Part 1
* * Surefire Report listed the number of tests, errors, failures, skipped, and success rate.

## Part 3 - Import Existing Maven Project

**Successfully able to clone and import into Eclipse.**

**Clean** - cannot run clean still 
> Error message: (default-clean)[m on project [36munirest-java-parent[m: [1;31mFailed to clean project: Failed to delete C:\Users\julia\OneDrive\Desktop\NovaSpring26\github-repos\unirest-java\target[m 

**Compile**- build successful

**Package** - build failure on something during testing
> > Error Message: [ERROR] Failed to execute goal [32morg.apache.maven.plugins:maven-surefire-plugin:3.5.4:test[m [1m(default-test)[m on project [36munirest-modules-jackson[m: [1;31mThere are test failures.[m
> > [ERROR] [1;31m[m
> > [ERROR] [1;31mSee C:\Users\julia\OneDrive\Desktop\NovaSpring26\github-repos\unirest-java\unirest-modules-jackson\target\surefire-reports for the individual test results.[m
> > [ERROR] [1;31mSee dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
> Verify - build failed because of test failing
> Error Message: [ERROR] Failed to execute goal [32morg.apache.maven.plugins:maven-surefire-plugin:3.5.4:test[m [1m(default-test)[m on project [36munirest-modules-jackson[m: [1;31mThere are test failures.[m
> [ERROR] [1;31m[m
> [ERROR] [1;31mSee C:\Users\julia\OneDrive\Desktop\NovaSpring26\github-repos\unirest-java\unirest-modules-jackson\target\surefire-reports for the individual test results.[m
> [ERROR] [1;31mSee dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.

**Install** - build failed
> Error Message: [ERROR] Failed to execute goal [32morg.apache.maven.plugins:maven-surefire-plugin:3.5.4:test[m [1m(default-test)[m on project [36munirest-modules-jackson[m: [1;31mThere are test failures.[m
> [ERROR] [1;31m[m
> [ERROR] [1;31mSee C:\Users\julia\OneDrive\Desktop\NovaSpring26\github-repos\unirest-java\unirest-modules-jackson\target\surefire-reports for the individual test results.[m
> [ERROR] [1;31mSee dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.