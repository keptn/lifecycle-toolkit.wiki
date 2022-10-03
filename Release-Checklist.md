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
- [ ] `kubectl apply -f ./keptn-lifecycle-operator-manifest/release.yaml`
- [ ] `kubectl apply -f ./lfc-scheduler/release.yaml`

_Verification Commands_
* `kubectl get pods -n keptn-lifecycle-controller-system`

_Verification_
- [ ] keptn-scheduler and klc-controller-manager Pods are running

**Install a sample application**

_Check out repository_
- [ ] `git@github.com:keptn-sandbox/lifecycle-controller.git`

_Install PodTatoHead_
- [ ] `cd lifecycle-controller/examples/podtatohead-deployment`
- [ ] `kubectl create namespace podtato-kubectl`
- [ ] `kubectl config set-context --current --namespace podtato-kubectl`
- [ ] `kubectl apply -f .`

_Verification Commands_
* `kubectl get keptnworkloadinstances --all`
* `kubectl get pods`

_Verification_
- [ ] Pre-Deployment Tasks are running (pods get started)
- [ ] After Pre-Deployment Tasks have finished, Pre-Deployment is succeeded
- [ ] After Deployment has succeeded, Post-Deployment gets started and finishes

**Remove pre-deployment tasks of applications**
_Change Manifest and apply_
* Select one of the workloads in the manifest of the podtatohead installation
* Remove the pre-deployment checks
* Increment the Version Number of the workload
- [ ] Re-apply the manifest: `kubectl apply -f .`

_Verification Commands_
* `kubectl get keptnworkloadinstances --all`
* `kubectl describe keptnworkloadinstances <e.g. podtato-head-podtato-head-entry-0.4.0>`

_Verification_
- [ ] There are no pre- and post-deployment tasks in the state and spec of the workload instance
- [ ] The correct version of the workload is displayed
- [ ] The workload deployment is working

**Upgrade test from version `x-1` to version `x`**

- [ ] Verify that all breaking changes are reported in the Changelog
- [ ] Test the Podtato example and make sure it works


# Trigger the Release

- [ ] Merge the release-please PR

# Final steps

Make the release public and announce it to the community via Slack.