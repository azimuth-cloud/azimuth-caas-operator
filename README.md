# azimuth-caas-operator

The CaaS operator runs Ansible playbooks as Kubernetes Jobs to create, update and delete Azimuth platforms.
A `ClusterType` names the Git repository and playbook for an appliance.
Each `Cluster` selects a version of that type and supplies the settings for one platform.

## Install the operator

The chart is published to [Quay](https://quay.io/repository/azimuth/azimuth-caas-operator-charts/azimuth-caas-operator?tab=tags).
To install version 0.24.4, run the following command.

```sh
helm upgrade --install azimuth-caas-operator \
  oci://quay.io/azimuth/azimuth-caas-operator-charts/azimuth-caas-operator \
  --version 0.24.4 --namespace azimuth-caas-operator --create-namespace --wait
```

See the [chart values](charts/operator/values.yaml) to change the Ansible runner image, the ARA URL or the variables passed to all playbooks.

## Try the example platform

Run this example from the repository root on a disposable Kubernetes cluster.
The [quick-test playbook configuration](tools/test_cluster_type.yaml) exercises the operator without provisioning OpenStack resources.

The test needs a shared SSH key in the `azimuth-caas` namespace and a Secret named `openstack` in the namespace where you create the platform.
Use a dummy value for this example.
The operator deletes the example cluster's credentials Secret when teardown succeeds.

```sh
kubectl create namespace azimuth-caas
key_dir=$(mktemp -d)
ssh-keygen -q -t rsa -N '' -f "$key_dir/id_rsa"
kubectl -n azimuth-caas create secret generic azimuth-sshkey \
  --from-file="$key_dir/id_rsa" --from-file="$key_dir/id_rsa.pub"
rm "$key_dir/id_rsa" "$key_dir/id_rsa.pub"
rmdir "$key_dir"
kubectl -n azimuth-caas create secret generic openstack --from-literal=clouds.yaml=unused
```

Register the cluster type and use its resource version in the example `Cluster` manifest.

```sh
kubectl apply -f tools/test_cluster_type.yaml
cluster_type=clustertypes.caas.azimuth.stackhpc.com/quick-test
kubectl wait --for=jsonpath='{.status.phase}'=Available "$cluster_type"
version=$(kubectl get "$cluster_type" -o jsonpath='{.metadata.resourceVersion}')
sed "s/REPLACE_ME_VERSION/$version/" tools/test_quick.yaml | kubectl -n azimuth-caas apply -f -
kubectl -n azimuth-caas wait --for=jsonpath='{.status.phase}'=Ready \
  clusters.caas.azimuth.stackhpc.com/quick-test --timeout=5m
```

To see the Ansible Jobs, run `kubectl -n azimuth-caas get jobs`.
When you have finished, delete the test `Cluster` to run its teardown playbook.

```sh
kubectl -n azimuth-caas delete clusters.caas.azimuth.stackhpc.com quick-test
```

## Development

Run `uv run tox` for the local unit tests and lint checks.
The [contributing guide](CONTRIBUTING.md) covers individual test environments and Helm snapshots.
The [functional test](tools/functional_test.sh) runs the example above and also checks what happens when a teardown playbook fails.
