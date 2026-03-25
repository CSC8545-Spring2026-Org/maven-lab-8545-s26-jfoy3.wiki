# Advanced Maven Lab

## Part 1
Check style is in properties, located in /src/main/resources/checkstyle-config-studio.xml

checkstyle:checkstyle The build is successful but got 3 warnings

checkstyle:check - got see exatly what the 3 Checkstyle violations were. 
if true - the build fails

report is in target\reports

Checkstyle Violations:
EmptyBlock: Must have at least one statement.
EmptyBlock: Must have at least one statement.
EmptyStatement: Empty statement.


## Part 2
site:site
Sections
- project information, dependencies, about, plugin management, plugins, summary, project reports whihc has the Checkstyle Report we just generated. 
Results in Reports: the checkstyle listed the checkstyle violations

## Part 3 - Import Existing Maven Project

Successfully able to clone and import into Eclipse.

Verify - build failed because of test failing