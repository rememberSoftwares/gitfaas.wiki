# Tutorial - Part 1

## Prerequisite

* Having followed part 1

## What will be covered here

Now that we have a working lambda that can be boot using the Gitfaas API we want to give it parameters at runtime.  
This way we can replace any given string and the lambda is not static anymore.  

## Let's go

### Updating the Kubernetes Job to take input parameters

Gitfaas can templatize any values inside your YAML. **But it does come with 3 default template variables that you MUST add to the YAML configuration.**

| Variable name | Description |
| --- | --- | --- |
| `{{RANDOM}}` | A random string that you should add to the name of your job. This way each new instance of the job will have a unique name. |
| `{{PAYLOAD}}` | This will be replaced by the content of the message sent to your lambda. Use it in ENV to access the value during runtime. |
| `{{FUNCTION_UID}}` | This UID represents the unique run of the lambda. This will be covered in PART 3 so you can forget about this for now. |

Let's add theses variable to our Job template:  
`replace_job.yaml`  
```
apiVersion: batch/v1
kind: Job
metadata:
  name: replace-job-{{RANDOM}}   # The RANDOM variable will be replaced at runtime by a random value.
spec:
  ttlSecondsAfterFinished: 3600
  backoffLimit: 1
  template:
    spec:
      containers:
      - name: reverse
        image: <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1 # Update the the image with your own
        env:
        - name: PALYLOAD
          value: "{{PAYLOAD}}"  # The PAYLOAD variable Will be replaced at runtime by the message sent to this lambda
      restartPolicy: Never
```
➡️ Commit the updated version of the Job to the Git repo.


### Update the python script to use the input parameters

```
import os
import base64
import json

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

main()
```
This updated version retrieves the PAYLOAD as env. The PAYALOAD env variable contains the message that we will send to the lamda during runtime.  

➡️ Rebuild the application
```
docker build . -t <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
docker push <URL_OR_ACCOUNT_NAME_OF_REGISTRY>/demo-gitfaas-replace:0.0.1
```  
> ⚠️ Here we choose to overwrite the tag 0.0.1 instead of making 0.0.2. You can choose to use 0.0.2 but then you must not forget to update the image tag inside the Kubernetes Job and commit !

### Start the lamdda

Let's define a payload in out terminal:
```
PAYLOAD=$(cat << EOF
{
  "source": "I like capgemini",
  "str-to-replace": "like",
  "replace-with": "want to burn"
}
EOF
)
```
Then we can send this payload to our new lamda by requesting the topic defined in Part 1.
```

```