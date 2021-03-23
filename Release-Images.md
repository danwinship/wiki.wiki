OpenShift release images come in four-ish types:

1. Official release images (and release candidates), hosted on `quay.io`.
2. CI images, built any time anything changes, hosted on `registry.ci.openshift.org`.
3. Nightly images, built once a night, hosted on `registry.ci.openshift.org`.
4. Cluster-bot images, built on demand by cluster-bot, hosted on `registry.build01.ci.openshift.org`.

The available builds of the first three types are listed on the [Release Status](https://openshift-release.apps.ci.l2s4.p1.openshiftapps.com/) page. Release images require a valid pull secret, which you can get by chasing links from https://try.openshift.com/.

CI and Nightly images require you to authenticate to the CI registry, which can be done by going to https://console-openshift-console.apps.ci.l2s4.p1.openshiftapps.com/ then clicking your name in the top right and then "Copy Login Command", and continuing from there.

Cluster-bot images require you to authenticate to the build cluster, which can be done by going to https://console.build01.ci.openshift.org/ then clicking your name in the top right and then "Copy Login Command", and continuing from there.

To get an installer binary that will install a given release, authenticate to the relevant registry and then do

```bash
oc adm release extract --command=openshift-install ${RELEASE_IMAGE}
```
