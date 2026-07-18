# Manifest Hydration

To hydrate the manifests in this repository, run the following commands:

```shell
git clone https://github.com/BenHesketh21/gitops-promoter-demo
# cd into the cloned directory
git checkout a89ac6f2103d5b82716dbd642ad25b8bbbcd677b
helm template . --name-template staging-helm-guestbook --namespace staging --values ./demo-apps/guestbook/env/e2e/values.yaml --include-crds
```
