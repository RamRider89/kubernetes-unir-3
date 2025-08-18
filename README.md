# kubernetes-unir-3

# Contenido:
- eksctl-cluster.yml
- eks/authors.yaml 
- eks/books.yaml 
- eks/mysql-secret.yaml 
- eks/mysql.yaml 
- eks/namespace.yaml

# eksctl-cluster.yml (Corregido)

# La API de eksctl para la configuración del clúster.
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

# --- Configuración del Clúster ---
metadata:
  name: unir-mean-cluster
  region: us-west-1
  version: "1.33"

# --- Configuración de los Nodos Trabajadores (Managed Node Groups) ---
# Los nodos son las instancias EC2 donde se ejecutarán los pods.
managedNodeGroups:
  - name: unir-worker-nodes # Nombre del grupo de nodos
    labels: { role: workers }
    instanceType: t3.medium # Tipo de instancia EC2
    desiredCapacity: 3 # Número de nodos deseados
    minSize: 3 # Número mínimo de nodos
    maxSize: 6 # Número máximo de nodos
    privateNetworking: true
    iam:
      withAddonPolicies:
        imageBuilder: true
    # Se ha eliminado el bloque 'iam' ya que no es compatible con 'managedNodeGroups'.
    # eksctl se encarga de crear el rol de IAM para el grupo de nodos administrado.

# COMANDOS
## creacion del cluster
eksctl create cluster -f eksctl-cluster.yml
kubectl config get-clusters
kubectl config get-contexts
kubectl get svc

## despliegue de aplicacion
kubectl apply -f eks/namespace.yaml
kubectl apply -f eks/

## verificacion
kubectl get pods -n unir-dev