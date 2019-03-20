# Content:
  - [Resources](#Resources)
  - [Authentication](#Authentication)
  - [Store Admin](#Store-Admin)
  - [Store (Public Backend)](#Store-Public-Backend)
  - [Trial Landscape](#Trial-Landscape)
  - [Try it Out](#Try-it-Out)
  - [Zeus](#Zeus)
  - [Low-Code Instance](#Low-Code-Instance)
  - [Istio](#Istio)
# Resources:
> **Download the following resources, before continue reading**
  - [rbac-config.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/rbac-config.yaml)
  - [auth.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/auth.yaml)
  - [keycloak.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/keycloak.yaml)
  - [store-admin.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/store-admin.yaml)
  - [store.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/store.yaml)
  - [landscape-trial.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/landscape-trial.yaml)
  - [zeus.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/zeus.yaml)

# Authentication
1. _Install [Helm](https://helm.sh/)_: `brew install kubernetes-helm`
1. _RBAC Configuration_: `kubectl create -f rbac-config.yaml`
     - **_rbac-config.yaml_**
       ```yaml
       apiVersion: v1
       kind: ServiceAccount
       metadata:
           name: tiller
           namespace: kube-system
       ---
       apiVersion: rbac.authorization.k8s.io/v1
       kind: ClusterRoleBinding
       metadata:
           name: tiller
       roleRef:
           apiGroup: rbac.authorization.k8s.io
           kind: ClusterRole
           name: cluster-admin
       subjects:
           - kind: ServiceAccount
             name: tiller
             namespace: kube-system
       ```
     - See also [Helm - RBAC](https://github.com/helm/helm/blob/master/docs/rbac.md#user-content-example-service-account-with-cluster-admin-role)
1. _Init [Tiller](https://docs.helm.sh/install/)_: `helm init --service-account tiller`
1. _Install [Cert-Manager](https://cert-manager.readthedocs.io)_: `helm install --name cert-manager --namespace kube-system stable/cert-manager`

     > **Note:** _The whole setup is based on [Let’s Encrypt](https://letsencrypt.org/) (free, automated, and open Certificate Authority)_

1. _Create **Auth Namespace**_: Based on the steps of [this](http://www.dirigible.io/blogs/2018/06/25/kubernetes_keycloak_postgresql_dirigible.html) blog, you can find and download the [auth.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/auth.yaml)
        `kubectl create -f auth.yaml`
    > **Note:** _Before creating the K8s resources, you should replace **<your-email-address<your-email-address>>** with an email address, that will be used for registration in [Let’s Encrypt](https://letsencrypt.org/)_

1. _Install [Keycloak](https://www.keycloak.org/)_: Following the steps of [this](http://www.dirigible.io/blogs/2018/06/25/kubernetes_keycloak_postgresql_dirigible.html) blog, you can find and download the [keycloak.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/keycloak.yaml)
        `kubectl create -f keycloak.yaml`
    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_

# Store Admin
1. _Install Store Admin_: Download the [store-admin.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/store-admin.yaml)
        `kubectl create -f store-admin.yaml`

    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_
1. _Configure Authentication_:
    - **Realm:** ``store-admin``
    - **Client ID:** ``admin``
    - **Root URL:** ``http://store-admin.<your-domain-name>``
    - **User Roles:** ``Everyone, Developer, Operator``

# Store (Public Backend)
1. _Install Store_: Download the [store.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/store.yaml)
        `kubectl create -f store.yaml`

    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_
1. _Configure Authentication_:
    > **None Required**

# Trial Landscape
1. _Install Trial Landscape_: Download the [landscape-trial.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/landscape-trial.yaml)
        `kubectl create -f landscape-trial.yaml`

    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_
1. _Configure Authentication_:
    - **Realm:** ``landscape-trial``
    - **Client ID:** ``trial``
    - **Root URL:** ``http://trial.<your-domain-name>``
    - **User Roles:** ``Everyone, Developer, Operator``
    - **Identity Provider:** ``github/google/etc..``

# Try it Out
1. _Install Try it Out_: Download the [try-it-out.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/try-it-out.yaml)
        `kubectl create -f try-it-out.yaml`

    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_
1. _Configure Authentication_:
    - **Realm:** ``try-it-out``
    - **Client ID:** ``trial``
    - **Root URL:** ``http://try.<your-domain-name>``
    - **User Roles:** ``Everyone, Developer, Operator``
    - **Identity Provider:** ``github/google/etc..``

# Zeus
1. _Install Zeus_: Download the [zeus.yaml](https://github.com/promart-io/promart-resources/blob/master/yaml/zeus.yaml)
        `kubectl create -f zeus.yaml`

    > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_
1. _Configure Authentication_:
    - **Realm:** ``zeus``
    - **Client ID:** ``admin``
    - **Root URL:** ``http://zeus.<your-domain-name>``
    - **User Roles:** ``Everyone, Developer, Operator``
    - **Identity Provider:** ``github/google/etc..``

# Low-Code Instance
1. _Install Dirigible_:
    > **TODO**
1. _Configure Authentication_:
    > **TODO**

# Istio
Disable Istio injections into the ``kube-system`` namespace

``kubectl label namespace kube-system istio-injection=disabled``