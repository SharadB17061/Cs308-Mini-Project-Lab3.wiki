# Requirements

This software provides a GUI to choose a plain ASCII text file and analyse the sentences in it.

Choose file: The user is able to browse his file system and select a text file for input. The GUI provides a button to view the contents of different files and their analysis.

Analyze: The software analyzes the sentences and provides statistics about the frequency of words (avoiding articles, prepostions and common parts of speech). Additionally, the software provides a histogram of the words in the file in graphical format. 

Extract: The user is able to input a file with keywords and extract all sentences containing these keywords in the original file.

## Aim:
A Python based tool to generate statistical information about words and sentences, given a text file as input, and address certain queries given an additional list of keywords. A GUI to support the given functionality with dynamic editing of text files.

## Input Format
An ASCII text file

## Data to be generated
Number of words
Number of sentences
Number of newlines
Most & Least frequently occurring words
Extract sentences which have at least 1 word from the given set of keywords

## Features in GUI
Visualization Support for histogram plot and computed statistics
Button to browse the file
Refresh option to dynamically update the statistics & histogram in case the file changes
Another button to browse the file containing keywords
Support to display the result of keywords query
