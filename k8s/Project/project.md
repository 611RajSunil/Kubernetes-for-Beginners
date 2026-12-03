## Deploying a Multi-Tier WordPress and MySQL Application Using Kubernetes_ Writeup

**Objective:** To deploy a multi-tier WordPress and MySQL application using Kubernetes with specific configurations for user roles, storage, service verification, namespace restrictions, quota limits, and data management.
**Tools required:** kubeadm, kubectl, kubelet, and containerd
**Prerequisites:** A Kubernetes cluster

### Components Included: 
*•	Pods:* The smallest deployable units in Kubernetes.
*•	Services:* Expose Pods to enable communication.
*•	Deployments:* Manage Pod replicas and ensure consistent application state.

### Deploy the WordPress and MySQL application using Kubernetes Pods and Services: 
**1)	Getting Started with Pods and Deployments**
	Create a deployment for MySQL
	Create a deployment for WordPress
	Apply the configuration

**2)	Creating and Verifying the Service**
	Create a Service for MySQL
	Create a Service for WordPress
	Apply the configuration
	Verify the Services
	Access the WordPress site 

**3)	Creating a Token and Working on the Dashboard**
	Install the Kubernetes dashboard
	Create a service account and token
	Apply the configuration and retrieve the token

**4)	Deploying WordPress with MySQL Integration and Persistent Storage**
	Create the Persistent Volume and Claim for WordPress
	Apply the configuration
	Create a Secret for MySQL Credentials
	Apply the configuration

**5)	Verify Persistent Storage and Application Functionality**
	Verify that the Persistent Volume Claim is bound
	Access the WordPress site using the exposed NodePort
	Create a test post in WordPress and ensure it persists even after restarting the Pod
	Reload the WordPress site and confirm the data is still present

**Summary**
This project demonstrates the deployment of a multi-tier application (WordPress with MySQL) on Kubernetes using robust features like Persistent Volumes, Secrets, and environment variables. It covers the implementation of various Kubernetes resources, including Deployments, Services, and Persistent Volume Claims. By completing this project, you gain practical experience with:
•	Configuring Kubernetes clusters for real-world multi-tier applications.
•	Managing sensitive data using Kubernetes Secrets.
•	Ensuring data persistence using Persistent Volumes and Claims.
•	Exposing services for external access and verifying application functionality.
Such projects enhance your ability to work as a Kubernetes Administrator and help organizations optimize their deployment strategies for modern containerized applications.

