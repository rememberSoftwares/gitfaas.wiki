# Tutorial - Part 3

## Prerequisite

* Having followed part 2

## What will be covered here

Now that we have a working lambda to wich we can pass input message we can now dive to the last part : Responding to Gitfaas.  
Each lambda comme with a uniq function UID. This UID can be used to POST a response from the lambda to Gitfaas.  
Then the creater of the lambda get access this returned value.

## Let's go

### Updating the Kubernetes Job to use the function UID

```
apiVersion: batch/v1
kind: Job
metadata:
  name: replace-job-{{RANDOM}}
spec:
  ttlSecondsAfterFinished: 3600
  backoffLimit: 1
  template:
    spec:
      containers:
      - name: reverse
        image: <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1 # Update the image with your own
        env:
        - name: PAYLOAD
          value: "{{PAYLOAD}}"
        - name: FUNCTION_UID          # <==
          value: "{{FUNCTION_UID}}"   # <== Here we define a new template variable that will be replaced during runtime
      restartPolicy: Never
```
➡️ Commit this new deployment

To force Gitfaas to pull your commit immediately you can do the following request (still need the port forward though):
```
$ curl http://127.0.0.1:5000/refresh
```

### Updating the lambda

```
import os
import base64
import json
import requests  # <== we add the new dependency

# Ie: Expected payload format in input message
# {
#    "source": "I like bananas",
#    "str-to-replace": "bananas",
#    "replace-with": "apples"
# }

def main():

    # Retrieving the base64 payload (the input message sent to this function)
    b64_message = os.environ.get('PAYLOAD', None)
    # Decoding base64 JSON payload into usable JSON
    str_message = base64.b64decode(b64_message).decode("utf-8")
    json_message = json.loads(str_message)
    replaced_string = json_message["source"].replace(json_message["str-to-replace"], json_message["replace-with"])
    print("Replaced string is : %s" % replaced_string)



    # ==> New lines are underneath <===

    # Extracting the function UID from the ENV
    function_uid = os.environ.get('FUNCTION_UID', None)

    # Creating the url
    url = "http://gitfaas:5000/response/" + function_uid # We append our function_UID so that Gitfaas knows who is talking to him.

    # We send a response to Gitfaas containing the replaced string. Setting content type to text/plain or application/json is a good practice.
    ret = requests.post(url, data=replaced_string, headers={'Content-type': 'text/plain'})
 
    print("Gitfaas responded with = %s" % ret.text)


main()
```

### Build the new version of the lambda

Now that we use the Request library to post our response to Gitfaas we need to add a `requirements.txt` to our sources files with the python dependency.  
`requirements.txt`
```
requests
```
We must also add it to the image by updating the dockerfile
```
FROM python:3.8-slim-buster
ENV PYTHONUNBUFFERED=1
WORKDIR /app
RUN groupadd -r demo && useradd -r -g demo demo && mkdir /home/demo && chown demo:demo /home/demo
USER demo
COPY requirements.txt requirements.txt     # <== We copy the new dependency file.
RUN pip install -r requirements.txt        # <== We install the dependency
CMD [ "python3", "-u", "main.py" ]
COPY main.py main.py
```

➡️ Rebuild the application
```
docker build . -t <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
docker push <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
```
