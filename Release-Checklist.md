This document describes the process currently used to create a new release.

**Install the Lifecycle Controller**

_Pre-requisites_
* `gh` cli or browser
* Kubernetes Cluster >= 1.24

_Get Build Artifacts_
* `gh run list`
* `gh run download <run id>`

_Install cert-manager and lifecycle controller_
- [ ] `kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.0/cert-manager.yaml`
- [ ] `kubectl apply -f ./keptn-lifecycle-operator-manifest/release.yaml
- [ ] `kubectl apply -f ./lfc-scheduler/release.yaml

_Verification Commands_
* `kubectl get pods -n keptn-lifecycle-controller-system`

_Verification_
- [ ] keptn-scheduler and klc-controller-manager Pods are running

**Upgrade test from version `x-1` to version `x`**

- [ ] Verify that all breaking changes are reported in the Changelog
- [ ] Test the Podtato example and make sure it works



# Trigger the Release


# Final steps

Make the release public and announce it to the community via Slack.