# 18.11.2024
* Handshake
Created a python-script that detects when voltage is flowing or not by building a circuit with a LED.

<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241118_Output.png" alt="handshake output" width="700"/>

<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241118_Circuit.png" alt="handshake circuit" width="300"/>

[Video of the "handshake"](https://github.com/nati2611/PDaI-Group7/blob/main/images/20241118_Handshake.mp4)

* UI
The text you write gets saved as a file (in case transmitting files would be easier in the end) but it works not perfect yet.
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241118_filesave.png" alt="Filesave" width="700"/>
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241118_savedFile.png" alt="Saved file" width="300"/>

---------------------------------------------------
# 19.11.2024

* Handhake UI

Now we have a start screen with which we can later initialize the connection of the two Raspberry Pis. A join button is added, when this is clicked the script waits 5 sec until the chat is displayed. Later this will be the amount of time until the connection is established.
The user can also leave the chat and get back to the start page.
Now the input field for the chat also has input validation. Because we only considered letters A-Z and a-z and no special chars in the Huffman code, only this chars should be possible.

<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241119_handshake_page.png" alt="handshake page" width="700"/>
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241119_handshake_loading.png" alt="handshake loading page" width="700"/>
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241119_leaveButton.png" alt="leave button" width="700"/>


* Clocking in Raspberry Pi

Today I made an update to the program to have check connectivity with self made wired connection on the breadboard which is going to be a platform for future messaging feature. 
The code establishes secure, synchronized, two-way communication between two Raspberry Pis: Raspberry 1 (receiver) and Raspberry 2 (sender). Raspberry 2 generates a clock signal on a GPIO pin, toggling it between HIGH and LOW at regular intervals (wait) using a separate thread. This clock ensures that both devices are synchronized during data exchange. Raspberry 2 transmits a specific data sequence (1, 2, 3, 4) via a sending pin while monitoring a receiving pin for responses from Raspberry 1.

Raspberry 1 listens for changes on the clock pin using event detection to maintain synchronization with Raspberry 2. It reads the transmitted data on its receiving pin, validating the sequence in order. Once Raspberry 1 detects the complete sequence, it responds back using its own sending pin, enabling secure two-way communication. This process ensures proper synchronization, data integrity, and reliable acknowledgment for establishing a secure connection. Proper GPIO setup and cleanup safeguard hardware resources, and threading on Raspberry 2 ensures uninterrupted clock signal generation for continuous operation.

<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241119_clock_Hardware.png" alt="clock hardware" width="700"/>
