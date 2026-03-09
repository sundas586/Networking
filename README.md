<img width="1267" height="636" alt="image" src="https://github.com/user-attachments/assets/3f89e637-8407-47fb-bb3b-41740a724536" />

- The range of ports is between 0 to 65535
  
<img width="1267" height="678" alt="image" src="https://github.com/user-attachments/assets/ef64a8c6-d4eb-4f32-b07c-44de4529dc77" />

- IP Address : (Internet Protocol address) A unique numerical label assigned to every device on a computer network, like the internet, allowing devices to communicate.
- Every device on a network like internet, must have an IP address for communication
- An IP address and a port number comes together to **_exchange data_** between devices over the internet

  <img width="1032" height="542" alt="image" src="https://github.com/user-attachments/assets/5c578e25-0a84-4ff8-8238-11d37df1eedc" />

  - If you need o send datta to a server, IP address can locate the geographical location of the sever
  - Such as whatt Continent, Country, City, so on

<img width="1257" height="255" alt="image" src="https://github.com/user-attachments/assets/0489b952-8764-47e4-b76f-98ee07d9e6bd" />

- So the IP address describes the location of a server and Port number describes which service (Web page, FTP, Email) you want to use on that server

<img width="1023" height="522" alt="image" src="https://github.com/user-attachments/assets/ed6cb98c-0d96-49d6-9bae-9dbc64a4ac97" />

- So if you browse 'www.google.com' on your computer, on the backend instead of google.com what is searched is actually :
- 215.114.85.177:80    ( 80 is the port number for http)

## Why Port number even for local machine 

- Port numbers are required even on a local machine (localhost or 127.0.0.1) because they identify which specific application or process should receive the incoming data, even when that data is not traveling over the internet. While an IP address (or localhost) tells the operating system which computer to send data to, the port number acts as a "door" or "apartment number" within that computer, directing the data to the correct application, such as a web browser, database, or email client.
