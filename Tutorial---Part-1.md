# Tutorial - Part 1 - Install, configure GF & start your first lambda

## Prerequisite

To follow this tutorial we assume that you have 
* a working Kubernetes cluster
* access to a public or private container storage system (DockerHub, Artifactory, Harbor, etc)
* python CLI installed localy

## What will be covered here

In this tutorial you will learn to install Gitfaas and connect it to a Git server.  
Next we will create a small python application that replaces a string inside an other. This will act as a simple lamda.    
The lambda will then be deployed in the cluster when Gitfaas is triggered by its API.  

## Let's go

### Installing and connecting to a Git serveur

**Cloning this repository**  
```
git clone https://github.com/rememberSoftwares/gitfaas.git
cd gitfaas\helm_chart
```
**Install using Helm**  
You need:  
* a Git server URL
* a Git username
* a personnal token for authentificating against the Git server  

More information on the git personal token : [here](https://github.com/rememberSoftwares/gitfaas/wiki/Setting-up-Personal-Token-authentification)  

```
helm dep update
helm install gitfaas . -n gitfaas --create-namespace --set app.git.url="<YOUR_REPO_URL>" --set app.git.userName="<A_GIT_USERNAME>" --set app.git.http.personalToken="A_GIT_PERSONNAL_TOKEN"
```
⚠️ If your branch name isn't "main", add `--set app.git.pullBranch="<YOUR_BRANCH_NAME>"`

➡️ Check if Gitfaas container is happy: `kubectl logs -n gitfaas gitfaas-XXXXXXX -c git -f`. If there is no errors then the Git repo has been correctly cloned and Gitfaas is ready to apply whatever you need.  

### Creating the replaced-string application

Let's create the python code for our lambda !

#### Step 1: Define what the application will take as input parameter

```
{
  "source": "I like bananas",
   "str-to-replace": "bananas",
   "replace-with": "apples"
}
```
The application should replace the word **"bananas"** by **"apples"** in the string "I like **bananas**"  
The final string would look like: "I like **apples**"  

#### Step 2:  Code the application

`main.py`
```
import json

def main():

    str_message = """
      {
        "source": "I like bananas",
        "str-to-replace": "bananas",
        "replace-with": "apples"
      }
    """

    # We load the input parameters (string) to JSON
    json_message = json.loads(str_message)

    # Creating a new string using python's .replace() method. We replace the term contained in "str-to-replace" with the one from "replace-with"
    replaced_string = json_message["source"].replace(json_message["str-to-replace"], json_message["replace-with"])

    print("Replaced string is : %s" % replaced_string)

main()
```

Now let's try the application
```
$ python3 main.py
Replaced string is : I like apples
```
It's working !  

#### Step 3: Build this application  
This is your futur lambda.  
Use this dockerfile to build the application  
`dockerfile`
```
FROM python:3.8-slim-buster
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY main.py main.py
RUN groupadd -r demo && useradd -r -g demo demo && mkdir /home/demo && chown demo:demo /home/demo
USER demo
CMD [ "python3", "-u", "main.py" ]
``` 
_This simple dockerfile copies your python script inside a python image. We also add a non root user for best practices_  

Build and deploy the application
* First you must create a folder/repo in your Docker Registry to store this image
> On docker hub click "Create Repository" once logged in.

```
docker build . -t <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
docker push <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
```

#### Step 4: Create a Kubernetes Job to deploy this application  
`replace_job.yaml`  
```
apiVersion: batch/v1
kind: Job
metadata:
  name: replace-job
spec:
  ttlSecondsAfterFinished: 3600
  backoffLimit: 1
  template:
    spec:
      containers:
      - name: reverse
        image: <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1 # Update the the image with your own
      restartPolicy: Never
```
You might need an image pull secret if you intend to pull an image from a private registry @todo link pull secret

Let's try the Job on the cluster:
```
$ kubectl apply -f replace_job.yaml -n gitfaas
$ kubectl logs replace-job-XXXXXXX -f -n gitfaas
Replaced string is : I like apples

# It's working. Now delete the job
$ kubectl delete job replace-job -n gitfaas
```

➡️ Commit this file to the Git repo linked to Gitfaas. Add the file to the root of the VCS folder.

#### Step 5: Define a listening topic to deploy the application

Gitfaas listens for messages sent on topics you define. To do just that you must define a simple JSON config that lists topics and the corresponding Kubernetes manifests to apply. These manifests are Jobs representing your lambdas but you can make Gitfaas apply any kind of Kubernetes ressources ([if authorized by RBAC before hand](https://github.com/rememberSoftwares/gitfaas/wiki/Enforcing-security-in-Gitfaas#a-look-at-the-default-rbac-configuration)). 

Let's create a topic `replace` that launches our job.  

`config.json`  
```
{
    "topics":[
        {
            "name": "replace",
            "configs": [
                "replace_job.yaml"
            ]
        }
    ]
}
```
This tells Gitfaas to apply the `replace_job.yaml` file whenever a message is received on the "replace" topic.

➡️Commit this config file to the Git repo.

_The path of this file can be set inside the helm chart though it's default value is `/config.json` so you dont have to change anything._  

ℹ️ **Gitfaas pulls new commits each 5 minutes.** You can call `/refresh` (GET) on Gitfaas to force the update. This is covered in Part 2 though.  


#### Step 6: Send a message on the topic to start your job

Gitfaas uses an HTTP API tllowing you to psot message on a particular. Let's try it.  

On one terminal we port-forward the Gitfaas service using `kubectl port-forward`:
```
$ kubectl port-forward -n gitfaas svc/gitfaas 5000:5000 # Gitfaas is now available on 127.0.0.1:5000
```
On another terminal:
```
$ curl -X POST 127.0.0.1:5000/publish/replace
```
ℹ️ Here we pusblish a message on the topic `replace`.  

Let's see if this has worked  
```
$ kubectl get pods -n gitfaas
replace-job-xxxx

$ kubectl logs -n gitfaas replace-job-xxxx
Replaced string is : I like apples
```
Good job ! It's working. Now if you delete the job and ask Gitfaas for another instance it will create the job again.  

This concludes part 1. You have done the most complicated part, continue to part 2 !  
