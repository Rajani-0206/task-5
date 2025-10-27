# task-5
In this task a packet capture was conducted. The tool Wireshark is used for the network capture. Many different types of protocols were displayed in this capture and their description is understood through this exercise.
The Wireshark application was opened and the the required filter was selected. For this task Wi-Fi filter was selected. The data packets are captured, that are only coming in or going out due to the usage of Wi-Fi.
The packet capture is started by clicking the start symbol. The data capture has started. After a certain amount of time the data capture is stopped by clicking on the stop symbol.
The data so far captured is saved as a pcap file.
The data is now analyzed for different protocols included in the packets captured, the information regarding the particular packet etc. The panel below the captured packets show the hex data of the data being shared.
The Different protocols are searched in the captured data by using the filters like TCP, UDP, QUIC etc. These protocols are recorded as screen shots.
The protocol QUIC is designed for low-latency communication. This is often used for HTTP/3. The addresses indicate communication between the destination and source. The details like ACK, PADDING, CRYPTO etc are part of a QUIC connection and data transfer. 
The protocol TLSv1.2 represents the Transport Layer Security for secured communication. The size of the packets varies, which indicates the different amount of application data being transfered. All packets are labeled as application data indicating that it carries some encrypted data for the security of the application details.
The protocol TCP is the Transmission Control Protocol. This indicates the traffic mainly from or to HTTPS, which is typically an encrypted web traffic. The term ACK represents acknowledgements, along with this sequences(Seq), Windows sizes (Win0) are also displayed in the captured packets. Len=0 means data payload is 0. Dup ACK represents duplicate acknowledgements. This happens due to packet loss or any out-of-order activity.
Other protocols like DNS, UDP etc were also observed.
Thus, the network packets or the data packets were captured and their information was observed, analyzed and understood.
