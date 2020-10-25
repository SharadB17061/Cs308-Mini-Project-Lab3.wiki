Table of Contents
=================

   * [Objective](#objective)
      * [Vision](#vision)
      * [Goals](#goals)
      * [Personas](#personas)
   * [Release](#release)
      * [Release name](#release-name)
      * [Release Date](#release-date)
      * [Milestones](#milestones)
      * [Dependencies](#dependencies)
   * [Features](#features)
      * [GUI](#gui)
      * [Relevant Statistics](#relevant-statistics)
      * [Visualize statistics](#visualize-statistics)
      * [Keyword sentence extraction](#keyword-sentence-extraction)
      * [Error Handling](#error-handling)


# Objective
## Vision
To develop a solution that aligns with consumer requirements, and is convenient & intuitive to use.
## Goals
Develop a GUI which can be used to select a plain text file and output the statistics relevant to the user.
## Personas
This product is intended for the course instructor of CS308, Aug - Dec 2020, IIT Mandi.

# Release
## Release name
TextAnalyzer v1.0.0

## Release Date
25.10.2020

## Milestones
<ul>
<li>Create a GUI interface </li>
<li>Implement text file selection </li>
<li>Calculate relevant statistics </li>
<li>Visualize statistics </li>
</ul>

## Dependencies
* Tkinter
* Matplotlib
* Numpy

# Features
## GUI
Users can browse their file system, select an input text file, and view the contents of different files and their analyses with a click of a button.

## Relevant Statistics
The software analyzes the sentences and provides statistics about the frequency of words (avoiding articles, prepostions and common parts of speech).
<ul>
<li>Word count</li>
<li>Sentence count</li>
<li>Newline count</li>
<li>Words occurring with highest and lowest frequency</li>
<li>Frequencies of all unique words</li>
</ul>

## Visualize statistics
The frequencies are required to be visualized in forms of histograms.

## Keyword sentence extraction
The software provides an interface to choose a file with a list of keywords. Using this, the software extracts all sentences containing one or more keywords from the first file
**Format** The keywords file is supposed to have keywords separated by newlines

## Error Handling
The software implements checks to ensure secure file access. Error messages are displayed on the top banner in such cases.