pipeline {

   agent any

   stages {

       stage('Checkout GitHub Code') {
           steps {
               checkout scm
               echo 'Source code downloaded from GitHub'
           }
       }

       stage('Check Java and Maven') {
           steps {
               sh '''
                   if [ -x /opt/homebrew/bin/brew ]; then
                       BREW=/opt/homebrew/bin/brew
                   elif [ -x /usr/local/bin/brew ]; then
                       BREW=/usr/local/bin/brew
                   else
                       echo "Homebrew not found"
                       exit 1
                   fi

                   BREW_PREFIX=$($BREW --prefix)

                   export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                   export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"

                   java -version
                   mvn -version
               '''
           }
       }

       stage('Execute Selenium Tests') {
           steps {
               sh '''
                   BREW_PREFIX=$(/opt/homebrew/bin/brew --prefix 2>/dev/null || /usr/local/bin/brew --prefix)

                   export JAVA_HOME="$BREW_PREFIX/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home"
                   export PATH="$JAVA_HOME/bin:$BREW_PREFIX/bin:$PATH"

                   mvn clean test
               '''
           }
       }
   }

   post {
       always {
           junit allowEmptyResults: true,
                 testResults: 'target/surefire-reports/*.xml'
       }
   }
}
