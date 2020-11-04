## Data Structures
Dictionary - Used to store unique words and their respective frequncy in the text file. <br>
Lists - Used to store skip words.

## Complexity
Time Complexity - O(nlogn) <br>
Space Complexity -  O(n)

## Libraries

Tkinter.filedialog - Used to create dialog boxes for browsing files.

Tkinter.scrolledtext - Used to implement scrollable windows. 

String.punctuation - Used to strip words of punctuation marks.

Collections.OrderedDict - An ordered dictionary preserves the order in which keys are inserted. 

Numpy and Matplotlib.pyplot - Used to create histogram. 

Os - Used to remove temporary intermediate text files created during selection of sentences with keywords. 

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
