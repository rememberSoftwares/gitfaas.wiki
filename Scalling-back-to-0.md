# What is scaling to 0 ?

Scaling to 0 means that when there is no requests there is no ressources being taken from the cluster. No pods, no volumes, nothing.  
The only ressource that persists in the Gitfaas pod.  
Then when a request is made Gitfaas will scale your lambda to 1. If a second request is made it will scale your lambda to 2. This means having 2 pods in the cluster.  
When both lambda are finished and exists the pods are deleted after some specified amount of time (specified by you).
  
ℹ️ Removing the 2 pods and being able to re-create them when a new request comes is what the process "scaling to 0" is all about.  

# Why scale to 0 ?

Having ressources deployed in the cluster that do nothing except wait for a request to happen is lost ressources (ie: ram and CPU). Even more when thoses resources are using volumes (which is rarely cheap).  

When the lambda is scaled back to 0, the ressources which were affected are also released and can then be used for other tasks.  

Scaling to 0 is all about managing ressources and the cost of the infrastructure.  

# How to scale to 0

This functionality is achieved using a Kubernetes key called `ttlSecondsAfterFinished`.  

Take the default job deployment and add this new key to it:  
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: some-pod-name-{{RANDOM}}
  namespace: <REPLACE_NAMESPACE>
spec:
  ttlSecondsAfterFinished: 60  # <= The magic comme from here
  template:
    spec:
      containers:
      - name: myfunction
        image: <REPLACE_YOUR_IMAGE>
        command: ["python3", "handler.py"]
        env:
        - name: PAYLOAD
          value: "{{PAYLOAD}}"
        - name: FUNCTION_UID
          value: "{{FUNCTION_UID}}"
      restartPolicy: Never
```

Setting `ttlSecondsAfterFinished: <NUMBER_IN_SECONDS>` allows Kubernetes to destroy the Job itself when it is finished.  
When the job is removed, so is the pod created. 60 seconds is a good value but if you need to check the logs then use a bigger value.  