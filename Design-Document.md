## Design Document


This document will give the design of the software

## Environment
The implementation will be in Python 3, with Tkinter for the GUI.

## Configuration File
To handle and parse the config file, Python's ConfigParser module will be used.

## Design
Search: The data from the data file will be read and the search string searched line-by-line. If the SelectAll option is not chosen, the search will end after the first match. The above is done by:

