# Intro to Maven Lab
## Part 1


14. I see the src/main/java as well as the src/test/java as we talked about in class. In src/main/java I see edu.studio.sample and ConsoleApp.java inside that with a "Hello Maven" print statement. In src/test/java I see edu.studio.sample and SampleTest.java. I see the pom.xml file and the Maven Dependencies Library. 


15. The key sections that I see the pom.xml are groupId, artifactId, version, properties, build which has plugins, and dependencies. Looks very similar to a html file which makes sense since xml is a markup language.

## Part 2

2. After running Maven clean I kept getting a Build Failure, Ms. O and I tried to troubleshoot it but kept getting Build Failure.

3. For this step I could run Maven Build but I could only make the goal compile (without clean) for the build to succeed. After running compile, it reported  skip non existing resourceDirectory and nothing to compile, all classes are up to date.

a. yes my build was successful

b. the compiled code is in target \target\classes\edu\studio\sample\ConsoleApp.class

c. One compiled class ConsoleApp.class. No compiled test classes. Yes this is what I expect because I did not run the goal test so not test classes were compiled.

d. Console output:

[INFO] Scanning for projects...
[INFO] 
[INFO] [1m------------------------< [0;36medu.studio:maven-lab[0;1m >------------------------[m
[INFO] [1mBuilding maven-lab 0.0.1-SNAPSHOT[m
[INFO]   from pom.xml
[INFO] [1m--------------------------------[ jar ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36mmaven-lab[0;1m ---[m
[INFO] skip non existing resourceDirectory C:\Users\julia\OneDrive\Desktop\NovaSpring26\github-repos\maven-lab-8545-s26-jfoy3\src\main\resources
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36mmaven-lab[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1;32mBUILD SUCCESS[m
[INFO] [1m------------------------------------------------------------------------[m
[INFO] Total time:  0.541 s
[INFO] Finished at: 2026-03-24T19:51:48-04:00
[INFO] [1m--------

4. I cannot run Maven clean, but I assume it will clear the target folder.

5. 

a. It compiled 1 source file SampleTest.java to target\test-classes. 

location: \target\test-classes\edu\studio\sample\SampleTest.class

b. It lists 0 Failures, so the tests did pass

c. One test was run in edu.studio.sample.SampleTest

d. plugins: resources, compiler, surefire

6. 
a. The final output of the package phase is Building jar with plugins jar and assembly.
b. jar and assembly
c. I had to use the command line to open the jar and it printed out 'Hello Maven' which makes sense because that is all the main java file did.

<img width="467" height="118" alt="image" src="https://github.com/user-attachments/assets/84e4a4a7-7d2c-461d-9eb1-dcdce523f29b" />


7.

b. Output of a) it printed out Hello Maven

<img width="280" height="137" alt="image" src="https://github.com/user-attachments/assets/fcccf39e-3b9c-4e16-a0ae-dfd96029ca66" />

8. 



