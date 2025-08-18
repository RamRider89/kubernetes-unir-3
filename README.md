# kubernetes-unir-3

# Estructura del Proyecto
El proyecto está organizado en un directorio raíz que contiene todos los archivos de configuración necesarios para el despliegue en Kubernetes.

# Contenido:
- eksctl-cluster.yml
- eks/authors.yaml 
- eks/books.yaml 
- eks/mysql-secret.yaml 
- eks/mysql.yaml 
- eks/namespace.yaml

# eksctl-cluster.yml V2

# Requisitos Previos
Para poder desplegar este proyecto, asegúrate de tener instalado y configurado lo siguiente:

- [x] AWS CLI: Configurarlo con las credenciales de un usuario o rol de IAM que tenga permisos de administrador para crear clústeres de EKS.
- [x] eksctl: Herramienta para crear y gestionar clústeres de EKS.
- [x] kubectl: Herramienta para interactuar con el clúster de Kubernetes.
- [x] Docker: Para la gestión de imágenes y contenedores.
- [x]  Imágenes Docker Publicadas: Las imágenes 
- ramrider89/unir-database-mysql:latest, 
- ramrider89/unir-authors-service:latest y 
- ramrider89/unir-books-service:latest deben estar publicadas en Docker Hub.


# COMANDOS
## Creacion del cluster
- eksctl create cluster -f eksctl-cluster.yml
- kubectl config get-clusters
- kubectl config get-contexts
- kubectl get svc

## Despliegue de aplicacion
- kubectl apply -f eks/namespace.yaml
- kubectl apply -f eks/

## Verificacion
- kubectl get pods -n unir-dev

## Eliminar el cluster
- eksctl delete cluster -f eksctl-cluster.yml --wait