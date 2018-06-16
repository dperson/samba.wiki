Welcome to the samba wiki!

***
# Example Usage For Common Sharing Scenarios
Concise and repurposable examples to illustrate common usage.  
_Open invite to add / update additional examples._

### Create a read only share accessible by anyone at docker host ip.
_Optionally_:
* Choose a name for the container
* Set container to restart automatically
* Enable the nmbd daemon to advertise the shares

**Assuming:**  
Docker host has a folder `/shared` and should be accessible as `\\host_ip\share_name`  

**Command:**  
`docker run -it --name samba --restart always --net=host -p 139:139 -p 455:455 -p 137:137/udp -p 138:138/udp -v /shared:/v_shared -d dperson/samba -s "share;/v_shared" -n`  

**Explaination:**  
`docker run -it` _docker run interactive terminal_  
`--name samba` _[optional] pick a name for our container_  
`--restart always` _[optional] auto restart on reboot_  
`--net=host` _using the default host network_   
`-p 139:139 -p 455:455` _default smb port bindings_  
`-p 137:137/udp -p 138:138/udp` _[optional] port bindings for 'nmbd' daemon to advertise the shares_  
`-v /shared:/v_shared` _host folder `/shared` and where it will be mounted in the container `/v_shared`_  
`-d dperson/samba` _container image_  
`-s "share_name;/v_shared"` _the share name`share_name` and folder in container `/v_shared` to share_  
`-n` _[optional] Start the 'nmbd' daemon to advertise the shares_