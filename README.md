Basic Server Setup Explanation


I configured a local web server us<img width="1274" height="801" alt="picture1" src="https://github.com/user-attachments/assets/2c9467ed-8224-4ab5-bd93-76a5c42849f7" />
ing Microsoft Internet Information Services (IIS) on Windows.

IIS was enabled through the Windows Features panel under “Turn Windows features on or off.” After installation, I verified the server was running by accessing http://localhost
 in a web browser.
 <img width="1256" height="789" alt="picture2" src="https://github.com/user-attachments/assets/a3eeff33-3450-4b31-8a38-21bf33efcb10" />


The default web root directory is located at:

C:\inetpub\wwwroot

Inside this directory, I created an index.html file to test the server functionality. When accessed through the browser, the custom HTML page loaded successfully, confirming that the server was properly configured.

<img width="1012" height="829" alt="picture3" src="https://github.com/user-attachments/assets/f3ae41f4-25e5-43ac-afae-749f3e3e2512" />

Services Configured:

Web Server (HTTP Service)

Default Web Site running on Port 80

<img width="1038" height="826" alt="picture4" src="https://github.com/user-attachments/assets/80cc3755-e8b6-4f9f-822b-3086d0fb714b" />

Static file hosting

Localhost access (127.0.0.1)

This setup demonstrates basic server configuration and web hosting functionality on a local machine.h
<img width="1019" height="818" alt="picture5" src="https://github.com/user-attachments/assets/370f0dd5-1f57-4053-b49b-25e8f7fa18cb" />
