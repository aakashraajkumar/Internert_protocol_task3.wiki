1. Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very short and contains no embedded objects. Do the following:  

1. Start up your web browser.  
2. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window. 
(We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured 
packets).  
3. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.  
4. Enter the following into your browser http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html 
Your browser should display a very simple, one-line HTML file.  
5. Stop Wireshark packet capture.

