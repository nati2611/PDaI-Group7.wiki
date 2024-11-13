# 12.11.2024
We split the tasks accordingly:
* Artur - establishing the connection between the two raspberries
* Michał - creating the Huffman coding
* Natalie - creating the web-UI

----------------------------------------
* Connection:
Used the application XCTU for the Xbee, a stable connection of 7kbps could be created between the two raspberry pi
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241112_Xbee.jpg" alt="xbee" width="300"/>

* Huffman:
First we used an overview how much which letter of the english alphabet occured.
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241112_Huffmann.jpg" alt="Huffman" width="300"/>

We decided to make our own evaluation and used the Harry Potter books for.
Michał created a python script to count and caltulate the percentage of the letters. But ended in a total of 75%, because the special chars were counted aswell.
The new adapted code reached 99% in total. To verify our numbers we used all 6 Harry Potter books. 
Now we have the numbers and have to do the actual Huffman coding.

* UI

We decied to keep the UI simple at the beginning. We can add features later if we have enough time. So far we have the skeleton, where the conversation takes place.
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241112_UI.png" alt="UI" width="300"/>

----------------------------------------
# 13.11.2024

* Connection
Tried the Gpio pins by using a simple LED circuit
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241113_Circuit.png" alt="Curcuit" width="300"/>

* Huffman
Finished [PDF Huffman](https://github.com/nati2611/PDaI-Group7/blob/main/images/Projekt_241113_012141.pdf)

* UI
Messages can be "sent" and the history is visible. But so far the answers from the bot are out of a random pool of answers.
<img src="https://github.com/nati2611/PDaI-Group7/blob/main/images/20241113_UI.png" alt="UI with history" width="300"/>
