
pipeline{

agent any // here any = the current VM

tools{
    maven 'mymaven' // here mymaven = the name of the maven tool configured in Jenkins
}

stages{ 
   stage('Checkout the code'){
      steps{
        git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
      }
   } 
   stage('Compile Code'){
    steps{
        sh 'mvn compile'
    }
   }
    stage('Review Code'){
    steps{
        sh 'mvn pmd:pmd'
    }
    post{
        success{
            recordIssues sourceCodeRetention: 'LAST_BUILD', tools: [pmdParser(pattern: '**/pmd.xml')]
        }
        failure{
            echo 'Code Review Failed'
        }
    }
   }
    stage('Test Code'){
    steps{
        sh 'mvn test'
    }
   }
    stage('Build Code'){
    steps{
        sh 'mvn package'
    }
   }
}
post{
    always{
        echo "pipeline to build java code completed"
        echo "Artifact is present in workspace/target folder"
    }
}

}
