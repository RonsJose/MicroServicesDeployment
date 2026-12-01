# MicroServicesDeployment

## Order Service GHCR package
<img width="759" height="1258" alt="image" src="https://github.com/user-attachments/assets/c84e00b8-f954-4800-ad75-a6f5bec25b40" />

## Catalog Service GHCR package
<img width="733" height="760" alt="image" src="https://github.com/user-attachments/assets/0f1437aa-78a3-4947-9d85-40de1bb3009a" />

## Containers running
<img width="1572" height="383" alt="image" src="https://github.com/user-attachments/assets/6d27e0b6-6e09-4e4c-8a5e-5bc781c0a304" />

## Order to catalog swagger request
<img width="1377" height="1102" alt="image" src="https://github.com/user-attachments/assets/d57abe7f-2613-4c29-81a1-ae34e8b40598" />

## Questions

- Because the dockerfile uses the jar file in the build process for the image, and to get the jar file you need to clean and package. Running this is the workflow makes sure that the code is compiled, tested and packaged into a jar that gets copied into the docker image. If it wasn't there, the jar file wouldnt exist and you wouldnt be able to build the image.
- The deployment repository can run the application wihtout source code because it is using the GHCR packages that already have the docker images prebuilt. And in the compose-deploy.yaml file it has the reference for the exact ones it needs for both the catalog and order services.
- It uses catalog rather than localhost because if it used localhost it would be listening for a microservice on port 8081 inside its own container, but catalog service is in another container so that would not work. But docker creates a virtual network that all the services in the compose-deploy.yaml file are in, and uses the name of the services as hostnames for its internal dns resolver. So when you use the name of the service catalog it gets resolved to the actual ip address of the catalog container in the virtual network.
