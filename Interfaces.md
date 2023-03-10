# INTERFACES

## GUI (Graphical User Interface)
### Purpose
Provide a GUI for the executable version of the Scripture Quotation Identification program which takes in Greek text or a text file containing Greek text and displays a list of verses potentially referenced by each clause Greek clause. Future iterations will allow multiple files to be processed at once, provide pagination for multiple file output, and allow the user to enable/disable various options to increase/decrease the level of confidence in each verse reference prediction.
### Progress
Currently, the GUI can bring in and temporarily store Greek input text or a text file containing Greek text. However, it does not yet output the predicted verse references, nor does it support any features intended to be implemented in future iterations.
### Dev Notes
The current version of the GUI makes use of the [PySimpleGui](https://www.pysimplegui.org/en/latest/) library. This library is based on keyed components and simple event listeners. While it makes code drafting extremely quick and easy, it lacks in capabilities for more complex applications.

## CLI (Command Line Interface)
### Purpose
Provide a CLI for the 

## WUI (Web User Interface)
### 