## Introduction

As Gitfaas applies manifests on Kubernetes clusters it must have the most solid security. There is a double mechanism to prevent application of unauthorized yaml manifests.  
* Gitfaas searches for keywords that are unauthorized. As it doesn't understand yaml it makes a plain text search. For instance Gitfaas won't apply RBAC ressources like ClusterRole. As it's making plain text search having the string "ClusterRole" appearing anywhere in the yaml, even in comments, will trigger the security and deny the deployment. We could have implement a yaml library that would understand Kubernetes "kind: XX" ressources but for security reasons we felt it was safer to search for strings in plain text. If the yaml library had a fault and could be broke it could result in applying unauthorized manifests.  
* Gitfaas leverages kubernetes RBAC mechanism to protect itself against the deployment of unauthorized ressources. During installation you can choose the scope of the ressources to be deployed. They can either be cluster wide or restricted to Gitfaas's namespace. Moreover only a subset of ressources are allowed to be deployed. This can be configured by adding new RBAC roles to the Gitfaas service account. Refer to the bellow documentation.  

## Gitfaas ressources banlist  

Gitfaas has a ressource banlist. When it is asked to apply a manifest that contains one the banned keywords the request is denied. The list is available inside the helm chart.  
To update the list edit the `helm_chart/values.yaml` and the key _app => apply => bannedKubeRessources_. This list can be updated with new Kubernetes ressources that you don't wish to be applied by Gitfaas even if asked to.  

## A look at the default RBAC configuration

Gitfaas is deployed with a Kubernetes service account name "gitfaas". Depending of the mode you defined in _rbac => scope_ it will only be able to apply ressources in Gitfaas namespace or everywhere:
| Parameter | value| Default |
| --- | --- | --- |
| `rbac.scope` | "namespaced" | Manifest can only be applied in the namespace where Gitfaas is currently installed. Setting no namespace will result in deploying in this namespace too. This is the default option and is the recommanded one. |
| `rbac.scope` | "clusterWide" | Manifests can be applied anywhere in the cluster. This can lead to security issues and is not recommanded. If you need to allow only certain namespaces you should prefer extending the default RBAC with new Roles and RoleBindings instead of opening access to the whole cluster |

For now, only the following ressources are allowed:
* pods
* deployments
* jobs

## Authorizing new ressources to be deployed

⚠️ Please note that allowing services might be a bad idea as someone could deploy a nodeport service and gain network access to ressources inside the cluster.  
To authorise new ressource read the following two sections.

### Update Gitfaas's banlist

Depending on the ressource you wish to allow, it might be part of the ban list. Check the banlist configuration inside the helm chart at _app => apply => bannedKubeRessources_ and remove the ressource. Note that if the ressource was banned it might be for a good reason and you shouldn't unban it.
⚠️ Read this section @link @todo about yaml injection

### Add RBAC configuration

You must create a Role and RoleBinding allowing this new ressource to be deployed by the service account Gitfaas. You might need a tutorial about RBAC @link @todo first if you don't understand what this is.

You can use this RBAC template:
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

ℹ️ Even though Gitfaas only applies it seems that it still needs the read access on ressources too. 

## Be aware of yaml injection during run time
