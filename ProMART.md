# Infrastructure
The **ProMART** platform is running inside a **Kubernetes** cluster, which is deployed through **Gardener**.

- [Gardener Dashboard](https://dashboard.garden.canary.k8s.ondemand.com)
- [Infrastructure - Setup](Infrastructure-Setup)

![](https://lh4.googleusercontent.com/NDoVDYmvGcFhAGS1glqS2Wy0GF9xRsPNLigweCs52sKK2RJH6Mdz1XX2fiDSAtpbDsCbx2ouVAcwYg=w1920-h969)

> **Note:** So far there is only a **dev** cluster, but the expectations are to have also **staging** and **prod** clusters. _Alternative to the Gardener service could be also [AWS EKS](https://aws.amazon.com/eks/)._


# Landscape

In each landscape there are two major pillars:
- [ProMART Platform](Landscape-Platform)
- [ProMART Marketplace](Landscape-Marketplace)