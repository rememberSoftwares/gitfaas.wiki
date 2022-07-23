## Introduction

As Gitfaas applies manifests on Kubernetes clusters it must be the most possibly secured. There is a double security mechanism to prevent application of unauthorized yaml manifests.
* Gitfaas searches for keyword that are unauthorized. As it doesn't understand yaml it makes a plain text search. For instance Gitfaas won't apply RBAC ressources like ClusterRole. As it's making plain text search if the string "ClusterRole" appears anywhere in the yaml, even in comments, then the deployment will be blocked. We could have implement a yaml library that would check for Kubernetes "kind: XX" ressource but for security reasons we felt it was safer to search for strings in plain text. If the yaml library had a fault it could be used to apply unauthorized manifests.  
* Gitfaas leverages kubernetes RBAC mechanism to protect itself against the deployment of unauthorized ressources. During installation you can choose the scope of the ressources to be deployed. They can either be cluster wide or restricted to Gitfaas's namespace. Moreover only a subset of ressources are allowed to be deployed. This can be configured by adding new RBAC roles to the Gitfaas service account. Refer to the bellow documentation.  

## Gitfaas ressources banlist  

Gitfaas has a ressource banlist. When it is asked to apply a manifest that contains one the banned keywords the request is denied. The list is available inside the helm chart.  
To update the list edit the `helm_chart/values.yaml` and the key _app => apply => bannedKubeRessources_. This list can be updated with new Kubernetes ressources that you don't wish to be applied by Gitfaas even if asked to.  

## A look at the default RBAC configuration

Gitfaas is deployed with a Kubernetes service account 

## Authorize new ressources to be deployed using RBAC and Gitfaas's banlist

## Be aware of yaml injection during run time
