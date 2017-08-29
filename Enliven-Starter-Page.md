Welcome to the enliven wiki!
## Init Git Repo for Enliven
`> mkdir enliven`  
`create enliven in GitHub as https://github.com/lattewalk/enliven`
`> git clone https://github.com/lattewalk/enliven.git`  
`> cd enliven`
`> git config --local user.name "lattewalk"`  
`> git config --local user.email "lattewalk@gmail.com"`  
`> cat >.gitignore`  
`cat >tgitignore
.gradle
build
!gradle/wrapper/gradle-wrapper.jar

hs_err_pid*
*.war
*.jar
*.ear
*.class

### STS ###
.apt_generated
.classpath
.factorypath
.project
.settings
.springBeans

### IntelliJ IDEA ###
.idea
*.iws
*.iml
*.ipr
target
build

### NetBeans ###
nbproject/private/
build/
nbbuild/
dist/
nbdist/
.nb-gradle/
^C
`
