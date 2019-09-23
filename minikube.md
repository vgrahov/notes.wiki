# How to run Minikube on KVM  
By Josphat Mutai on https://computingforgeeks.com/how-to-run-minikube-on-kvm/

Install Docker Machine KVM driver  
The last item to install is the Docker machine driver for KVM. Download the binary and make it executable.
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/docker-machine-driver-kvm2  
chmod +x docker-machine-driver-kvm2  
sudo mv docker-machine-driver-kvm2 /usr/local/bin/  
```