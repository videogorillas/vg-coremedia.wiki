Welcome to the vg-coremedia wiki!

### Release instructions

1. Create branch and push some changes **DO NOT CHANGE SNAPSHOT VERSION IN pom.xml**
2. Create pull request to *master*
3. After accept and TC build merge *your_branch* to *master*
4. Checkout to *releases-branch* 
5. Merge *releases-branch* with *master* 
6. `mvn release:prepare` and agree with questions
7. Return changes to master via pull request.
