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
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images//20241119_handshake_loading.png" alt="handshake loading page" width="700"/>
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images///20241119_leaveButton.png" alt="leave button" width="700"/>

* Clocking in Raspberry Pi

For the handshake a clock is needed to recognise the handshake. For this two LED are used. One for the tact of the clock and one for the handshake. We also tried to use the internal clock of the Raspberry Pis but this caused some chaos and a needed a rebot. After a lot of wires and tries the two devices should be connected with each other through cable.

