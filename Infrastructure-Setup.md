# Setup
1. **Authentication:**
    - _Install [Helm](https://helm.sh/)_: `brew install kubernetes-helm`
    - _RBAC Configuration_: `kubectl create -f rbac-config.yaml`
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
    - _Init [Tiller](https://docs.helm.sh/install/)_: `helm init --service-account tiller`
    - _Install [Cert-Manager](https://cert-manager.readthedocs.io)_: `helm install --name cert-manager --namespace kube-system stable/cert-manager`
        > **Note:** _The whole setup is based on [Let’s Encrypt](https://letsencrypt.org/) (free, automated, and open Certificate Authority)_

    - _Create **Auth Namespace**_: Following the steps of [this](http://www.dirigible.io/blogs/2018/06/25/kubernetes_keycloak_postgresql_dirigible.html) blog, you can find and download the [auth.yaml](http://www.dirigible.io/img/resources/yaml/auth.yaml)
        `kubectl create -f auth.yaml`
        > **Note:** _Before creating the K8s resources, you should replace **<your-email-address<your-email-address>>** with an email address, that will be used for registration in [Let’s Encrypt](https://letsencrypt.org/)_

    - _Install [Keycloak](https://www.keycloak.org/)_: Following the steps of [this](http://www.dirigible.io/blogs/2018/06/25/kubernetes_keycloak_postgresql_dirigible.html) blog, you can find and download the [keycloak.yaml](http://www.dirigible.io/img/resources/yaml/keycloak.yaml)
        `kubectl create -f keycloak.yaml`
        > **Note:** _Before creating the K8s resources, you should replace **<your-domain-name<your-domain-name>>** with your domain name (e.g. ingress.pro.promart.shoot.canary.k8s-hana.ondemand.com)_