# Text File Analysis and Word Frequency Report

## Project Overview

This project reads a UTF-8 text file and generates a basic text analysis report. It calculates the number of lines and words, normalises words for counting and displays the five most frequent words.

## Objectives

- Open the input file using UTF-8 encoding.
- Read and process the file using a `with` statement.
- Count the total number of lines and words.
- Convert words to lowercase.
- Remove punctuation from the beginning and end of each word.
- Count word frequencies using a dictionary or Counter.
- Display the five most frequent words.
- Handle missing files with a friendly error message.

## Tools and Technologies

- Python 3.
- Python standard library.
- `collections.Counter`.
- `string.punctuation`.

## Input

The program reads a UTF-8 encoded text file supplied by the user or specified through the program's input configuration.

## Project Workflow

1. Obtain the input filename.
2. Open the file using UTF-8 encoding and a `with` statement.
3. Read the contents of the file.
4. Calculate the total number of lines.
5. Split the text into words and calculate the total word count.
6. Convert each word to lowercase.
7. Remove punctuation from both ends of each word.
8. Count the frequency of each normalised word.
9. Display the five most frequent words.
10. Handle `FileNotFoundError` and display a helpful message instead of an error traceback.

## Evaluation

The output is checked against the input text to verify the line count, word count and word-frequency results. The program should also correctly combine words with different capitalisation and remove punctuation at word boundaries.

## Expected Outcome

A text-analysis report showing the total number of lines, total number of words and five most frequent words, with graceful handling of missing input files.

## Author

M. Ayshwarya
