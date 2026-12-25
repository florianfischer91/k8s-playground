
helm repo add secrets-store-csi-driver https://kubernetes-sigs.github.io/secrets-store-csi-driver/charts
helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver --namespace kube-system

kubectl label ns openbao pod-security.kubernetes.io/enforce=privileged
helm upgrade -i openbao openbao/openbao -f k8s-playground/openbao/values.yaml
kubectl create namespace openbao