Table of Contents
=================

      * [1. Introduction](#1-introduction)
         * [1.1 Need and Purpose](#11-need-and-purpose)
         * [1.2 Intended Audience](#12-intended-audience)
      * [2. Description](#2-description)
         * [2.1 Features](#21-features)
         * [2.2 Functions](#22-functions)
            * [2.2.1 Relevant Statistics](#221-relevant-statistics)
            * [2.2.2 Visualize statistics](#222-visualize-statistics)
            * [2.2.3 Keyword sentence extraction](#223-keyword-sentence-extraction)
         * [2.3 Users](#23-users)
         * [2.4 Operating Environment](#24-operating-environment)
            * [2.4.1 Hardware](#241-hardware)
            * [2.4.2 Software](#242-software)


## 1. Introduction
### 1.1 Need and Purpose
There is a need for a convenient solution for analyzing plaintext files and extracting statistics and key sentences from it. 
TextAnalyzer fills these need by providing a GUI which can be used to select a plain text file and output the statistics relevant to the user. It allows the user to provide a file with keywords and extract all the sentences containing keywords from the original file.
### 1.2 Intended Audience
While the software is intuitive to use, this document is intended for any user who wishes to understand the software's advanced features and capabilities.

## 2. Description
### 2.1 Features
_Text Analyzer_ is a minimal Python application that is installed and run locally. It is intended for novice users and is quite intuitive, with extensive error checking to ensure correct usage.

### 2.2 Functions
The software accepts a plaintext file as input for the text and keywords. It has the following functionality:
#### 2.2.1 Relevant Statistics
The software analyzes the sentences and provides statistics about the frequency of words (avoiding articles, prepostions and common parts of speech).
<ul>
<li>Word count</li>
<li>Sentence count</li>
<li>Newline count</li>
<li>Words occurring with highest and lowest frequency</li>
<li>Frequencies of all unique words</li>
</ul>
The software has a refresh functionality to update these statistics dynamically when the text file changes on disk.

#### 2.2.2 Visualize statistics
The frequencies are required to be visualized in forms of histograms.

#### 2.2.3 Keyword sentence extraction
The software provides an interface to choose a file with a list of keywords. Using this, the software extracts all sentences containing one or more keywords from the first file
**Format** The keywords file is supposed to have keywords separated by newlines

### 2.3 Users
1. Students
2. Teachers

### 2.4 Operating Environment
#### 2.4.1 Hardware
_Text Analyzer_ requires an entry-level computer without any considerable memory requirements.

#### 2.4.2 Software
The _Text Analyzer_ software can be run on any OS that has a Python3 interpreter.