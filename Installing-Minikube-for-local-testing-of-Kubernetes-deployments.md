## Prerequisites

Before proceeding, ensure the following tools are installed on your system:

### Helm
Helm is a package manager for Kubernetes. Install it using the instructions below:

- **Windows**: Download the installer from the [Helm releases page](https://github.com/helm/helm/releases) and follow the installation steps.
- **Mac**: Use Homebrew:
    ```bash
    brew install helm
    ```
- **Linux**: Use the following command:
    ```bash
    curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
    ```

### kubectl
`kubectl` is the command-line tool for interacting with Kubernetes clusters.

- **Windows**: Download the binary from the [kubectl releases page](https://kubernetes.io/docs/tasks/tools/install-kubectl/) and add it to your PATH.
- **Mac**: Use Homebrew:
    ```bash
    brew install kubectl
    ```
- **Linux**: Install using the following command:
    ```bash
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    chmod +x kubectl
    sudo mv kubectl /usr/local/bin/
    ```

### Minikube
Minikube is required to run a local Kubernetes cluster.

- **Windows**: Download the installer from the [Minikube releases page](https://github.com/kubernetes/minikube/releases) and follow the installation steps.
- **Mac**: Use Homebrew:
    ```bash
    brew install minikube
    ```
- **Linux**: Install using the following command:
    ```bash
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
    sudo install minikube-linux-amd64 /usr/local/bin/minikube
    ```

Verify the installation of each tool by running the following commands:
```bash
helm version
kubectl version --client
minikube version
```

## Starting Minikube and configuring Nginx

To start Minikube and enable the Nginx addon, follow these steps:

1. Start Minikube with the desired driver:
    ```bash
    minikube start
    ```

2. Enable the Nginx ingress addon:
    ```bash
    minikube addons enable ingress
    ```

3. Enable the ingress-dns addon:
    ```bash
    minikube addons enable ingress-dns
    ```

4. Verify that the addons are enabled:
    ```bash
    minikube addons list
    ```
    Look for `ingress` and `ingress-dns` in the list and ensure their statuses are `enabled`.

5. Retrieve the Minikube IP:
    ```bash
    minikube ip
    ```

6. Update the CoreDNS ConfigMap to forward DNS lookups for `localhost` to the cluster. Edit the ConfigMap using the following command:
    ```bash
    kubectl edit configmap coredns -n kube-system
    ```

    Add the following block after the `.:53` section, using the same indentation as that section, and replacing `<MINIKUBE_IP>` with the IP retrieved in the previous step:
    ```
    localhost:53 {
        errors
        cache 30
        forward . <MINIKUBE_IP>
    }
    ```

7. Save and exit the editor. Restart the CoreDNS pods to apply the changes:
    ```bash
    kubectl rollout restart deployment coredns -n kube-system
    ```
    Alternatively, you can delete the CoreDNS pods to force a restart:
    ```bash
    kubectl delete pod -l k8s-app=kube-dns -n kube-system
    ```

## Deploying an Application Using Helm

### (Optional) Load Docker Images into Minikube
#### This may be necessary for locally built images or manually pulled images.

1. Build your Docker image locally:
    ```bash
    docker build -t <image-name>:<tag> .
    ```
2. Load the image into Minikube:
    ```bash
    minikube image load <image-name>:<tag>
    ```
3. Verify the image is available in Minikube:
    ```bash
    minikube ssh -- docker images
    ```

4. Run the following command to enable access to deployed applications:
    ```bash
    sudo minikube tunnel
    ```
    Since the application is hosted on `localhost`, no changes to the host file are required.

## Optional Utilities

### Minikube Dashboard

To open the browser-based Kubernetes Dashboard run the following in a separate command line window.
```bash
minikube dashboard
```

### Kubernetes Command Completion
Enable command completion for `kubectl`:
```bash
source <(kubectl completion bash) # for Bash
echo "source <(kubectl completion bash)" >> ~/.bashrc # add to .bashrc for persistence

source <(kubectl completion zsh) # for Zsh
echo "source <(kubectl completion zsh)" >> ~/.zshrc # add to .zshrc for persistence
```

### kubens and kubectx
Install `kubens` and `kubectx` for easier namespace and context switching:
1. Follow the installation guide: https://github.com/ahmetb/kubectx#installation
2. Verify the installation:
   ```bash
   kubens
   kubectx
   ```

### k9s
Install `k9s` for a terminal-based UI to manage Kubernetes clusters:
1. Follow the installation guide: https://k9scli.io/topics/install/
2. Verify the installation:
   ```bash
   k9s version
   ```