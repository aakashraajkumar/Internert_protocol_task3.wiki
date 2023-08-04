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

**NO**
![Screenshot (63)](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/e992df5b-5a2f-4c6b-8751-1181e49bb879)

9. Inspect the contents of the server response. Did the server explicitly return the contents of the 
file? How can you tell?

![Screenshot_11](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/ff113ef5-1657-4c47-b866-8cf0ceaa85ce)

10.Now inspect the contents of the second HTTP GET request from your browser to the server. Do 
you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIED
SINCE:” header? 

![Screenshot_10](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/42d01fee-37b7-43a3-aa12-1c44cd8d5f1a)

11. What is the HTTP status code and phrase returned from the server in response to this second HTTP GET? Did the server explicitly return the file’s contents? Explain.

The server didn't return the file's of the contents since the browser loaded it from the cache. 
![Screenshot (63)](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/1d7caaf8-956f-46d7-bb70-fb3c13e02682)

**3. Start up your web browser, and make sure your browser’s cache is cleared.**

12. How many HTTP GET request messages did your browser send? Which packet number in the trace contains the GET message for the Bill or Rights?

**No.of. GET request:** 02
**PACKET NUMBERS:** 48,62.
![Screenshot (63)](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/8a7b1866-8a13-4e1a-b6d4-39773cdc1710)

13. Which packet number in the trace contains the status code and phrase associated with the response to the HTTP GET request?

**PACKET NUMBER:** 60.
**PACKET NUMBER:** 64.
![Screenshot_14](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/62160f3b-e58d-4647-a3a2-d8a733de9109)

![Screenshot_15](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/53972647-19ba-4067-928e-b72c91bf993e)

14. What is the status code and phrase in the response?

![Screenshot_14](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/62160f3b-e58d-4647-a3a2-d8a733de9109)

![Screenshot_15](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/53972647-19ba-4067-928e-b72c91bf993e)

15. How many data-containing TCP segments were needed to carry the single HTTP response and 
the text of the Bill of Rights?

TCP sengments needed to carry single HTTP response: 4
![Screenshot_16](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/6240c842-3499-47d7-8958-a543c300d933)

16. What is the server’s response (status code and phrase) in response to the initial HTTP GET 
message from your browser?
![Screenshot_17](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/2a0dfbaa-cef6-461a-9e22-9912e9d3cd1a)

17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?

![Screenshot_18](https://github.com/aakashraajkumar/Internert_protocol_task3/assets/73184652/50daea31-9272-43ee-8fa3-05638712cbd8)



