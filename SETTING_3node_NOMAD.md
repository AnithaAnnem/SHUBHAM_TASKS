**1. Install the docker on all nomad nodes**

```
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```
**2. Install Nomad on all nomad nodes**
```
wget https://releases.hashicorp.com/nomad/1.10.2/nomad_1.10.2_linux_amd64.zip
sudo apt install unzip -y
unzip nomad_*.zip
sudo mv nomad /usr/local/bin/
nomad version
```
**3. create the below dir on the noamd nodes**
```
sudo mkdir -p /opt/nomad
sudo mkdir -p /etc/nomad.d
```

**4. Nomad Config**

on all the 3nodes open the below location and paste the content in the file 

open
```
sudo nano /etc/nomad.d/nomad.hcl
```

and paste the below file for example the file should look like this 
```
data_dir  = "/opt/nomad/data"
bind_addr = "0.0.0.0"

advertise {
  http = "172.31.21.102"
  rpc  = "172.31.21.102"
  serf = "172.31.21.102"
}

server {
  enabled          = true
  bootstrap_expect = 3
  
  # This MUST be inside the server block
  retry_join = [
    "172.31.21.102",
    "172.31.24.158",
    "172.31.20.47"
  ]
}

client {
  enabled = true
}
```

Then , cretae a service file for the nomad

```
sudo nano /etc/systemd/system/nomad.service
```
and the paste below content

```
[Unit]
Description=Nomad

[Service]
ExecStart=/usr/local/bin/nomad agent -config=/etc/nomad.d
Restart=always

[Install]
WantedBy=multi-user.target
```

**after once adding the above file run the below commands**
```
sudo systemctl daemon-reload
sudo systemctl enable nomad
sudo systemctl start nomad
sudo systemctl status nomad.service.
```

once the nomad is up and running you can check the ui of the nomad in the browser by giving the url like http://<pub_ip>:4646 so now you can see the ui of the nomad

**and later run the following commands**
```
nomad server members 
nomad node status
nomad job status && nomad job status job_name 
nomad alloc logs <alloc_id>
nomad operator raft list-peers 
```

**To enter inside the container running from a Nomad job, first you need to identify:**
- Which allocation is running
- Which Docker container belongs to that allocation
- Then use docker exec
 
**To Check allocation details run the below command**
```
nomad alloc status alloc_id
```

SSH into the correct node

and then 
Check Docker containers 
```
docker ps
```
Enter inside the container  
```
docker exec -it <container_id> /bin/bash 
```
and 

If bash is unavailable: follow this commnd 
```
docker exec -it ab123cd456 /bin/sh
```
