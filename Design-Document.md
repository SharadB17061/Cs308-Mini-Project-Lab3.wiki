## Data Structures

## Tradeoffs

## Libraries
from tkinter import *
from tkinter import filedialog 
from tkinter import scrolledtext
from string import punctuation
from collections import OrderedDict 
import numpy as np
import matplotlib.pyplot as plt
import os
## Other design-related things

## Database & Schema

## Environment
The app is implemented in Python 3, with Tkinter for the GUI.

## Configuration File
To handle and parse the config file, Python's ConfigParser module will be used.

## Design
The GUI is split into two sides, the left shows relevant information regarding the selected file, and the right pane provides the user with 5 buttons with different functions:
1. **Browse Files** opens up a file browser in the current directory. On choosing a file, the app populates the left side with 
    - the count of words, sentences, newlines
    - the most and least frequent word(s)
    - the frequencies of all the words
2. **Refresh Stats** reads the file again and refreshes statistics
3. **Plot Frequencies** plots the frequencies of the words in a histogram
4. **Browse Keyword File** opens up a file browser in the current directory to choose the file with keywords.
5. **Keyword Sentences** opens up a new window and displays all the sentences from the main file that contain one or more keywords from the keyword file.
