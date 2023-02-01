## Introduction

As Gitfaas applies manifests on Kubernetes clusters it must have the most solid security possible. There is a double mechanism to prevent applications to apply unauthorized yaml manifests on your cluster.  
* **Gitfaas searches for keywords that are unauthorized.** As it doesn't understand yaml structure it makes a plain text search. For instance Gitfaas won't apply RBAC ressources like ClusterRole. As it's making plain text search having the string "ClusterRole" appearing anywhere in the yaml, even in comments, will trigger the security and deny the deployment. We could have used a YAML parser library that understands yaml structure (ie: "kind: XX")  but for security reasons we felt it was safer to search for strings in plain text. If the YAML library had a fault and could be beat it could result in applying unauthorized manifests. The list of banned keywords can be set in the Helm chart.  
* **Gitfaas leverages kubernetes RBAC mechanism to protect itself** against the deployment of unauthorized ressources. During installation you can choose the scope of the ressources to be deployed. They can either be cluster wide or restricted to Gitfaas's namespace. By default only a subset of ressources are allowed to be deployed. This can be configured by adding new RBAC roles to the Gitfaas service account. Refer to the bellow documentation.  

## Gitfaas ressources banlist  

Gitfaas has a ressource banlist. When it is asked to apply a manifest that contains one of the banned keywords the request is denied. The list is available inside the helm chart.  
To update the list edit the `helm_chart/values.yaml` at _app>apply>bannedKubeRessources_. This list can be updated with new Kubernetes ressources that you don't wish to be applied by Gitfaas even if asked to.  

## A look at the default RBAC configuration

Gitfaas is deployed with a Kubernetes service account name "gitfaas". Depending of the mode you defined in _rbac>scope_ it will only be able to apply ressources in Gitfaas namespace or anywhere in your cluster. The two available modes are "namespaced" and "clusterWide".  
| Parameter | value| Default |
| --- | --- | --- |
| `rbac.scope` | "namespaced" | Manifest can only be applied in the namespace where Gitfaas is currently installed. Setting no namespace in your manifests will result in deploying inside Gitfaas namespace. This is the default option and is the recommanded one. |
| `rbac.scope` | "clusterWide" | Manifests can be applied anywhere in the cluster. This can led to security issues and is not recommanded. If you need to allow only certain namespaces you should prefer extending the default RBAC with new Roles and RoleBindings instead of opening access to the whole cluster |

For now, only the following ressources are allowed:
* pods
* deployments
* jobs

## Authorizing new ressources to be deployed

⚠️ Please note that allowing services might be a bad idea as someone could deploy a nodeport service and gain network access to ressources inside the cluster. Even though you could use the ban list to ban any yaml using the word "NodePort".  
To authorise new ressource read the following two sections.

### Update Gitfaas's banlist

Depending on the ressource you wish to allow, it might be part of the ban list. Check the banlist configuration inside the helm chart at _app>apply>bannedKubeRessources_ and remove the ressource. Note that if the ressource was banned it might be for a good reason and you shouldn't unban it.  
⚠️ Read this section [section](https://github.com/rememberSoftwares/gitfaas/wiki/Enforcing-security-in-Gitfaas#beware-of-yaml-injection-during-run-time) about yaml injection

### Upgrade RBAC configuration

To allow Gitfaas to apply a ressource not covered by the default RBAC configuration you must add a new Role and RoleBinding connected to the Gitfaas service account. You might need a [tutorial about RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) first if you don't understand what this is.

You can apply this RBAC template:
```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: gitfaas-custom-rl
rules:
# Update the following two examples (pods/deployments) to match your needs
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["patch", "create", "update", "get", "list"]   # This allows all actions on the 'pod' ressource
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["patch", "create", "update", "get", "list"]   # This allows all actions on the 'deployment' ressource
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: gitfaas-custom-rb
subjects:
- kind: ServiceAccount
  name: gitfaas
  namespace: {{ .Release.Namespace }}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: gitfaas-rl
```
The helm chart doesn't allow users to extend RBAC configuration for now. So you must apply this RBAC config yourself.  
ℹ️ Even though Gitfaas only applies manifests it still needs the read access on ressources to work properly. 

## Beware of yaml injection during run time

Gitfaas allows templating the manifests at runtime. This is a great functionnalty but can also lead to potential hacks. For instance, lets say you deploy a pod and leave a tag at the end :
```
apiVersion: batch/v1
kind: pod
metadata:
  name: hello
spec:
  template:
    spec:
      containers:
      - name: hello
        image: busybox
        command: ['sh', '-c', 'echo "Hello from Gitfaas!" && sleep 3600']
      restartPolicy: OnFailure
{{some-tag-to-add-config}} # <== here
```
During runtime when this yaml is applied someone could inject a completly new ressource inplace of the tag. For instance a service using NodePort wich would let an attacker gaining access to a software inside your cluster.  

For example:  
```
$ NODE-PORT-CONFIG="---\napiVersion: v1\nkind: Service\n  labels:\n    app: hello\n  name: evil-svc\nspec:\n  - name: http\n    port: 3000\n    protocol: TCP\n    targetPort:\n3000  selector:    app: hello\n  type: NodePort\n"

$  curl http://gitfaas/<topic>?some-tag-to-add-config=$(NODE-PORT-CONFIG)
```
Here we define a NodePort service on one line and then ask Gitfaas to apply our Pod.  
It will replace at runtime the tag {{some-tag-to-add-config}} with the value of $NODE-PORT-CONFIG.  

The final manifest that will be applied is:
```
apiVersion: batch/v1
kind: pod
metadata:
  name: hello
spec:
  template:
    spec:
      containers:
      - name: hello
        image: busybox
        command: ['sh', '-c', 'echo "Hello from Gitfaas!" && sleep 3600']
      restartPolicy: OnFailure
---
apiVersion: v1
kind: Service
  labels:
    app: hello
  name: evil-svc
spec:
  - name: http
    port: 3000
    protocol: TCP
    targetPort: 3000
  selector:
    app: hello
  type: NodePort
```
After being applied the malicious attacker will have access to the application from outside the cluster.  
ℹ️ Note that this hasn't been tested but might be plausible scenario.  
To be on the safe side Gitfaas uses the security features depicted in this page. The banlist and RBAC is the best way to block unintended use of Gitfaas templating system.  
It comes with a default set of values but you can add more depending on your needs.  

