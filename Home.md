# Project - Cloud Native Monitoring Application

![project](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/b6ba34dd-5ebf-4b55-a509-f3c6a0e5df8e)

## Output:

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/4541463c-3f5c-46a2-b9a4-3871be89143e)

## About the project:
Python Flask application: Flask is a lightweight Python web framework that provides useful tools and features for creating web applications in the Python Language. It gives developers flexibility and is an accessible framework for new developers because you can build a web application quickly using only a single Python file.

### app.py

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/a0045379-e412-439e-9300-8c470f7dba0e)

In the above code, the Flask App is designed in such a way that it'll keep track of your CPU and MEMORY utilization continuously and it'll alert you with a Message whenever the CPU or MEMORY utilization exceeds 80%. I have used the psutil module of Python which contains the build in functions like "cpu_percent()" and "virtual_memory()" which will show us the current CPU and MEMORY percent accordingly. The requirements.txt file will contain all the necessary modules to be installed for running the app on your machine. 

## Dockerized Application:

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/1b2a5e51-f9cb-4637-a2f2-3c471b8133d0)

### Dockerfile:
***

Dockerfile is used to build the docker images. It will convert the application into a docker image.

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/df36260e-16b3-4e65-a58d-b4cae0d21173)

* In this dockerfile I have used Python as a base image. Use the below command to build the docker image.

          $docker build -t my-flask-app .
* After creating the docker image, create a docker container using the below command.

          $docker run -d my-flask-app -p 5000:5000

## AWS ECR:
Amazon Elastic Container Registry (Amazon ECR) is an AWS managed container image registry service that is secure, scalable, and reliable.
## Boto3:
Boto3 is the name of the Python SDK for AWS. It allows you to directly create, update, and delete AWS resources from your Python scripts. Boto3 makes it easy to integrate your Python application, library, or script with AWS services.

Here, we are creating a ECR repository and pushing our docker image into ECR repo.

## ecr.py
![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/9e6ae8ad-a9af-45e6-a4cb-ffde8d37f717)

* Once the ecr.py file is run successfully, the ECR repo gets created and we will get the repositoryUri.
* To push the docker image into our ECR, we need to run the "push command" which is displayed as below in your ECR repository.

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/696bbe1b-e85b-4285-83a4-6ed05f4f33b0)

* Now, the docker image is successfully pushed into our ECR.

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/7786c6c2-e8bc-416f-9250-0ff1c92888b5)

## Creating EKS Cluster and Node Groups
Amazon Elastic Kubernetes Service (Amazon EKS) is a managed service that you can use to run Kubernetes on AWS without needing to install, operate, and maintain your own Kubernetes control plane or nodes.
* Create a EKS cluster, security group with port 5000 enabled since we exposed our docker image to 5000 port.
* Create a Node Group with 2 nodes having Instance of type "t2.micro".
### Creating Deployment and Service in eks.py file
![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/01287273-8c3f-4d87-9496-99b915992776)

![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/1fc36232-f2aa-4004-9c1c-5453e2aa6d49)

In order of authentication for the image which is on our ECR private registry, we need to create the "secret" file inside the k8s cluster which has the necessary information regarding your EKS cluster for authentication purpose. And you need to call the secret file using the following block of code in your deployment file or else will get "ImagePullBackOff" error.
        
        image__pull__secrets=[
	client.V1LocalObjectReference(name=”<your-secret-file-name>”)
        ]

Now, use the below commands to check the pods, deployment and service created in AWS EKS:

        kubectl get pods -n default
        kubectl get deployment -n default
        kubectl get svc -n default

Once the pod is up and running, run the below port-forward command to expose the service:
   
        kubectl port-forward svc/<service-name> 5000:5000


***
![image](https://github.com/Rekkha-Shri/CloudNativeMonitoringApplication/assets/136299028/ef155a90-c8ec-4e57-ae4d-a26c49f6c19e)


Hence, our application is deployed on Kubernetes cluster. 
To conclude our project, we have created a Python Flask application which indicates our system memory and CPU Utilization, then containerized our application by building a docker image using Dockerfile. Then we have pushed it to our ECR repo. At last, created the EKS cluster and nodes to deploy our application on Kubernetes.