pipeline{
    
    agent {label "dev"};
    
    stages{
        stage("code clone"){
            steps{
               git url: "https://github.com/devdangi491-ai/two-tier-flask-app.git", branch: "master"
            } 
        }
        stage("Trivy File System Scan"){
            steps{
                sh "trivy fs . -o results.json"
            }
        }
        stage("Build"){
            steps{
                sh "docker build --no-cache -t two-tier-flask-app ."
            }
        }
        stage("Test"){
            steps{
                echo "Developer / Tester test likh ke dega..."
            }
        }
        stage("Push to Docker Hub"){
            steps{
                withCredentials([usernamePassword(
                    credentialsId:"dockerHubCreds1",
                    passwordVariable:"dockerHubPass", 
                    usernameVariable:"dockerHubUser"
                    )]){
                    
                    sh "docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}"
                    sh "docker image tag two-tier-flask-app ${env.dockerHubUser}/two-tier-flask-app"
                    sh "docker push ${env.dockerHubUser}/two-tier-flask-app:latest"
                    
                    }
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose up -d --force-recreate flask-app"
            }
        }
    }
}


