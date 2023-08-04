1. Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:  

1. Start up your web browser.  
2. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. 
(We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured 
packets).  
3. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.  
4. Enter the following into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html 
Your browser should display a very simple, one-line HTML file.  
5. Stop Wireshark packet capture.

![Screenshot_0](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/e3cea6b6-26d1-4fac-bc2b-cbcc7e08aad3)

**By looking at the information in the HTTP GET and response messages, answer the following questions.**

1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?

**Browser version**
![Screenshot_1](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/9ae86486-79cc-4436-ac6a-0c224c76b26d)

**Server version**
![Screenshot_2](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/8ebbebca-194f-4b9d-add5-021b9bff01b4)

2. What languages (if any) do your browser indicate that it can accept to the server?

![Screenshot_3](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/d863e9ee-1e48-4e06-a231-b6ae4642ef0c)

3. What is the IP address of your computer?

![Screenshot_4](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/1f2c34a3-88ef-4482-b2a8-d982bc37f498)


3.What is the IP address Of the **gaia.cs.umass.edu server**?

![Screenshot_5](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/5a627558-4c50-4cd0-b042-568d41c530a5)

4. What is the status code returned from the server to your browser?

![Screenshot_6](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/30276346-ba24-4167-a62c-bb9b85d01d79)

5. When was the HTML file that you are retrieving last modified at the server?

![Screenshot_7](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/9fd83a1e-e2d4-4da6-9cc3-1aef8be0248e)

6. How many bytes of content are being returned to your browser?

![Screenshot_8](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/a29243f0-0137-4214-bca7-3a39e60243a2)

7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

![Screenshot_9](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/817af719-371d-43ac-8c7b-97e5bf9a4115)

**2. Before performing the steps below, ensure your browser’s cache is empty.**

8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET?











