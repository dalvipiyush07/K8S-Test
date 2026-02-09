# test
Q1. What is the smallest unit that Kubernetes deploys?

--> B. Pod

Q2. Which Kubernetes object is used to expose pods to network traffic?

--> C. Service

Q3. Which Service type is used only for internal communication inside the cluster?

--> C. ClusterIP

Q4. You want to access an application using <NodeIP>:<Port> 
Which Service type should you use?

--> B. NodePort

Q5. Which Service type is mainly used in cloud environments to expose
applications externally?

--> C. LoadBalancer

Q6. A pod is deleted accidentally. Which pod type can automatically recreate it?

--> C. Pod managed by Deployment

Q7. Which pod type is used to run initialization tasks before the main container
starts?

--> B. Init Pod

Q8. Containers inside the same pod communicate using:

--> 

Q9. Which Service assigns a stable internal IP address automatically?

--> C. ClusterIP

Q10. You created a Service, but traffic is not reaching the pod.
What is the most common reason?

--> B. Label mismatch

Q11. Which Kubernetes component provides DNS-based service discovery?

--> B. kube-proxy

Q12. You want a pod to always run on a specific node.
Which pod type is used?

--> C. Static Pod

Q13. Which Service type exposes a fixed port on every node?

--> B. NodePort

Q14. You want pods inside the cluster to access an application using a DNS name.
Which Service type should you use?

--> C. ClusterIP

Q15. Which command shows the IP address of a pod?

--> C. kubectl get pods -o wide

Q16. You created a LoadBalancer Service in a local cluster.
What usually happens?

--> C. Pod is deleted

Q19. Which command is used to list all Services in a namespace?

--> B. kubectl get svc

Q20. Two pods in the same namespace want to communicate.
What is the recommended Kubernetes way?

--> 



# Practical Assignment 
## Task:
1.You are given an application image that runs a web server.
2.Perform the following steps:
Create a Deployment that runs the application with at least 2 pods.
Ensure all pods are created successfully and are in Running state.
Create a NodePort Service to expose the application.
Access the application from a browser using:
http://<NodeIP>:<NodePort>
Verify that the application output is visible in the browser.
Take a screenshot of the browser output

## Solution:
1. Create a Deployment:

```bash
@master:/home/ubuntukubectl create deployment web-server --image=nginx --replicas=2=2```
```

2. Verify that pods are running:

```bash
kubectl get pods
```
![](./running.png)

4. Get the NodePort assigned to the Service:

```bash
kubectl get svc web-server
```

## Output 1

![](./o-1.png)

## Output 2

![](./o-2.png)
