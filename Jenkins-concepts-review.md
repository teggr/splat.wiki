
# Start up logs

    Running from: C:\tools\jenkins\jenkins.war
    webroot: $user.home/.jenkins
    Jenkins home directory: C:\Users\robin\.jenkins found at: $user.home/.jenkins
    INFO: Started ServerConnector@740abb5{HTTP/1.1,[http/1.1]}{0.0.0.0:8181}
    INFO:
    *************************************************************
    *************************************************************
    *************************************************************
    Jenkins initial setup is required. An admin user has been created and a password generated.
    Please use the following password to proceed to installation:
    a82d8689a5b4494aae83ad30c257def3
    This may also be found at: C:\Users\robin\.jenkins\secrets\initialAdminPassword
    *************************************************************
    *************************************************************
    *************************************************************
    export JENKINS_HOME=/home/username/jenkins
    JENKINS_ARGS="--webroot=/var/cache/jenkins/war --httpPort=$HTTP_PORT --ajp13Port=$AJP_PORT"

https://wiki.jenkins.io/display/JENKINS/Starting+and+Accessing+Jenkins

https://wiki.jenkins.io/display/JENKINS/Administering+Jenkins