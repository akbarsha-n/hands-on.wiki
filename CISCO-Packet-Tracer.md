# **DHCP Setup**

(Server IP always static)
* Step 1 : Open the Cisco packet tracer, arrange the 6 systems and 1 switch and 1 server.
* Step 2 : Connect with automatic wire for 6 systems with switch and Server.

![assign dviz](https://github.com/user-attachments/assets/4ec912e0-bd2f-4b44-b440-f6b7050b76e8)


* Step 3 : Assign IP address for every devices except switch.
* > Click the Server IP address, set up IP address in desktop (static).

![ip add](https://github.com/user-attachments/assets/b734731c-9db1-4f00-b787-b96c236fd3b5)


*  Step 4 : Next move to left side services, Click the "DHCP" services in  set (Pool Name), must be ON Interface service "ON".

![Screenshot (37)](https://github.com/user-attachments/assets/0848e322-f019-429c-8bae-81a2708a657c)




# DNS setup
* Step 1 : Open the Cisco packet tracer, Assign the 1 Persnol computer connect with switch and 2 server.


* Step 2 : And then, Assign the IP address for Server and 1 systems.
_example : (192.168.10.1 for Host server),(192.168.10.5 for DNS Server),(192.168.10.2 for PC)_


* Step 3 : Set a DNS address in DNS server Desktop inside of apply the address and PC also apply inside of desktop. after then we should apply in PC config panel, type the Gateway address (192.168.10.1) and type the below box of DNS server (192.168.10.5).



* Step 4 : just check the connection using to CMD PROMPT in "ping 192.168.10.1" it will be reply from server.

![Cmd ping ss](https://github.com/user-attachments/assets/4103e9f6-3af0-4bca-8da3-6c980b75c3cd)


* Host server have a some files like index.html that file is located in Host server services.
* Go to DNS server services inside of DNS click that. set up new domain name of that file (name) and type the address of Host server.

* then go to PC Browser and search the domain name next will be get output.


![outputofdrowser](https://github.com/user-attachments/assets/db6f8774-b759-4eab-9229-f19b1545ee99)




# **Simulation HTTP protocol using CISCO packet tracer.**


* Cisco packet tracer is free, cross-platform visual simulation tool that allows users to create and test network topologies and configurations without the need for expensive hardware.
* It's very supported for practice networking concepts.

## Let's Start.
* Open a Cisco Packet Tracer.
* Do drag and drop the virtual persnol computer (pc) of 3 systems.
* and also drag and drop the Server and switch.
* Click the server then assign a IP address unique, for example (90.90.90.0)
* should be assign a unique IP Configuration for 3 systems, for example (90.90.90.1)

* Connect the wire (Automatically Choose Connection type) It is in the lower left corner.

## get connect with
* 3 system with switch and switch with server.

* click the server and move to Services then alter a html file.
* click the pc and also click the browser, type the server ip address that's it will be show the output of server base.

### _if you want to see the simulation packet sharing, it is in the lower left corner_