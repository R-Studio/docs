# Go

## Crash Course by Adrian Liechti
*Kubebuilder is a framework for building Kubernetes APIs using [custom resource definitions (CRDs)](https://kubernetes.io/docs/tasks/access-kubernetes-api/extend-api-custom-resource-definitions).*


### Kubebuilder
```
## You have to run the following commands in WLS, because Windows is not supported by kubebuilder  

# WSL prepare
# Install WSL Extension in your vs code


# Install make as a pre-requistes of kubebuilder
apt install make

# Init a new project and create a new API (CRD)
kubebuilder init --domain example.local --repo gitlab.example.com/devops/operator --license none
kubebuilder create api --group core --version v1 --kind NotDevsResourceQuota --resource --controller

make manifests
make install

# You can run the operator locally by issue the following command
#make run

## Don't forget to run `make install` when you change the CRD definition
```


https://book-v1.book.kubebuilder.io/basics/simple_controller.html



