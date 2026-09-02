---
title: Helm chart v3
author: Budibase
hidden: false
published_at: '2023-12-08T13:45:00.000Z'
---
<Image align="center" src="https://files.readme.io/3823092-helm_aku2uz.png" />

## Helm chart v3

This update fixes several bugs in the Budibase Helm chart, making it far easier to run Budibase in Kubernetes. If you have previously tried to run Budibase in Kubernetes and had difficulty, this update will have made the process much easier. 

**In this update:**

1. We no longer bundle ingress-nginx. If you were relying on this to supply an ingress controller to your cluster, you will now need to deploy that separately. You'll find guidance for that here: [https://kubernetes.github.io/ingress-nginx/](https://kubernetes.github.io/ingress-nginx/).
2. We've upgraded the version of the CouchDB chart we use from 3.3.4 to 4.3.0. The primary motivation for this was to align the CouchDB chart used with the CouchDB version used, which has also updated from 3.1.1 to 3.2.1. Additionally, we're moving away from the official CouchDB to one we're building ourselves.
3. We've separated out the supplied AWS ALB ingress resource for those deploying into EKS. Where previously you enabled this by setting ingress.enabled: false and ingress.aws: true, you now set awsAlbIngress.enabled: true and all configuration for it is under awsAlbIngress.
4. The HorizontalPodAutoscaler that was configured at hpa.enabled: true has been split into 3 separate HPAs, one for each of apps, worker, and proxy. They are configured at services.\{apps,worker,proxy}.autoscaling.