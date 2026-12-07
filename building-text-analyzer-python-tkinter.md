# Building a Text Analyzer with Python and Tkinter

## Introduction

The Text Analyzer is a desktop application built with Python and Tkinter. It allows users to select a text file, examine its contents, and identify frequently used words.

The project started as a simple word-counting exercise. During development, it grew to include default and user-defined word exclusions, a re-analysis feature, and a more informative statistics display.

One important lesson from the project was that useful text analysis involves more than counting words. The application also needs to handle different file encodings and give users control over which words appear in the results.

## Features

The application provides the following features:

- Select and analyze `.txt` files through a file dialog.
- Count the number of lines.
- Display the total word count before exclusions.
- Display the word count after exclusions.
- Count characters in the original text.
- Display the ten most frequent words after exclusions.
- Automatically exclude a predefined collection of common English words.
- Allow users to enter additional excluded words, separated by commas.
- Double-click a word in the results to add it to the exclusion list.
- Re-analyze the last selected file without opening the file dialog again.
- Attempt to read UTF-8 and UTF-16 text files using a conservative encoding strategy.
- Run offline without external Python packages.

## Technologies Used

### Python

Python handles file reading, text processing, word extraction, frequency counting, and application logic.

### Tkinter and ttk

Tkinter provides the graphical interface. The application uses buttons, labels, an entry field, a list box, file dialogs, and message boxes.

### Regular Expressions

The `re` module extracts words from the text:

```python
re.findall(r"\b\w+\b", text.lower())
```

This expression identifies sequences of word characters and converts the text to lowercase before counting, so words with different capitalization are treated as the same word.

### collections.Counter

`Counter` calculates word frequencies. Its `most_common(10)` method returns the ten most frequent words after exclusions have been applied.

### pathlib

The `pathlib` module manages project paths. The program creates a local `data` directory when it starts. Selected text files can still be located elsewhere on the computer.

## How the Application Works

### 1. Selecting a Text File

The user clicks **Select Text File** to open a file dialog. The dialog is filtered to show `.txt` files.

After a file is selected, the application passes its path to the analysis function. The name of the selected file is displayed in the main window.

The program also remembers the selected path. This makes it possible to analyze the same file again without browsing for it.

### 2. Reading the File and Handling Encodings

Text files can use different character encodings. An application that assumes every file is UTF-8 may fail when it encounters a file saved in another format.

The final version uses a dedicated file-reading function that tries:

- **UTF-8 with BOM support:** `utf-8-sig`
- **UTF-16:** `utf-16`

If neither encoding works, the application displays an error message asking the user to save the file using UTF-8.

An earlier development version also tried Latin-1. This was removed because Latin-1 can decode almost any byte sequence. A successful read therefore does not prove that the file was actually saved in that encoding. The result can look readable while containing incorrectly interpreted characters.

The final approach is deliberately conservative: it supports common Unicode text files rather than silently guessing at an unsupported encoding.

### 3. Extracting Words

The application converts the text to lowercase and uses a regular expression to extract words:

```python
all_words = re.findall(r"\b\w+\b", text.lower())
```

This provides a basic way to separate words from punctuation and ensures that capitalization does not create separate entries.

For example, `Python` and `python` are counted as the same word.

This is a straightforward approach for general text analysis, although it is not a complete linguistic solution. Contractions, hyphenated expressions, and language-specific word rules may need more advanced handling.

### 4. Applying Default and Custom Exclusions

Common words such as articles, conjunctions, and prepositions can dominate a frequency list without providing much insight.

The application therefore includes a predefined set of English stop words. Users can add their own exclusions in a comma-separated input field.

For example:

```text
you, your, ai, like
```

The application converts these entries to lowercase, removes empty entries, and combines them with the default stop-word set.

The analysis then creates a filtered list containing only words that are not in the combined exclusion set.

This makes the tool more flexible because different documents may contain different words that a user considers unhelpful.

### 5. Displaying Two Word Counts

An important improvement was to distinguish between the original word count and the filtered word count.

The application calculates:

- **Words (all):** The number of words extracted from the original text, before exclusions.
- **Words (after exclusions):** The number of words remaining after default and user-defined exclusions.

For example, if a document contains 1,000 extracted words and 250 are excluded, the application displays 1,000 for the original count and 750 for the filtered count.

This distinction prevents the filtered result from being mistaken for the total number of words in the document.

The application also displays:

- **Lines:** The number returned by Python's `splitlines()` method.
- **Characters:** The length of the original text string, including spaces and punctuation.

### 6. Finding the Ten Most Common Words

After exclusions have been applied, the application passes the remaining words to `Counter`:

```python
common_words = Counter(filtered_words).most_common(10)
```

The ten most frequent words and their counts are displayed in a list box.

The list is based on the filtered words, so excluded words do not appear in the results.

### 7. Re-analyzing the Selected File

The first version required users to select the file again whenever they wanted to change the analysis.

The re-analysis feature improved this workflow. The application stores the last selected file path and enables the **Re-analyze File** button after a successful analysis.

Users can now:

1. Select a text file.
2. Review the statistics and top ten words.
3. Enter additional words in the exclusion field.
4. Click **Re-analyze File**.
5. Review the updated results without reopening the file dialog.

The selected file remains the same while the exclusion rules are adjusted.

### 8. Adding Words by Double-Clicking

Typing every unwanted word manually can become repetitive.

To make the process easier, the application supports double-clicking a word in the top-ten list. The selected word is added to the custom exclusion field if it is not already present.

The user can then click **Re-analyze File** to update the results.

This small interaction makes it easier to refine an analysis step by step.

## User Interface

The main window contains:

- A **Select Text File** button.
- A **Re-analyze File** button, enabled after a file has been analyzed.
- A label showing the selected filename.
- Statistics for lines, all words, filtered words, and characters.
- A comma-separated custom exclusion field.
- A list of the ten most frequent words after exclusions.
- An Exit button.

The window was enlarged during development to give the additional controls and results more room.

## Project Structure

The project can be organized as follows:

```text
text-analyzer-python/
├── text_analyzer.py
├── README.md
├── building-text-analyzer-python-tkinter.md
├── requirements.txt
├── .gitignore
├── data/
│   └── sample.txt
└── screenshots/
    └── main-window.png
```

The `text_analyzer.py` file contains the application. The `data` directory is created by the program and can contain sample text for testing. The `screenshots` directory contains images for the README.

The application does not need to store the files being analyzed in the project directory. Users can select `.txt` files from other locations.

## Challenges and Lessons Learned

Several useful programming concepts came up during development:

- **File handling:** Reading external files and handling operating-system errors.
- **Text encodings:** Supporting common Unicode encodings and reporting unsupported files clearly.
- **Regular expressions:** Extracting word-like sequences from text.
- **Frequency analysis:** Using `Counter` to identify common words.
- **Sets:** Combining default and user-defined exclusion lists.
- **GUI development:** Building an interface with Tkinter and ttk.
- **Event handling:** Responding to double-clicks in a list box.
- **State management:** Remembering the last selected file for re-analysis.
- **User experience:** Reducing repeated file selection and making results easier to interpret.

A particularly useful lesson was that statistics need clear definitions. Showing only a filtered word count can be misleading if users assume it represents every word in the document. Displaying both counts makes the behavior transparent.

Another lesson was that encoding fallbacks should be chosen carefully. A decoder accepting a file does not necessarily mean it has interpreted the text correctly.

## Limitations and Future Improvements

The application is intended for basic text analysis. Possible improvements include:

- Sentence and paragraph counting.
- Average word length.
- Reading-time estimation.
- A word-frequency chart.
- Exporting statistics and word frequencies to CSV.
- Support for Markdown and other text-based formats.
- More advanced word recognition for contractions and hyphenated terms.
- Additional language-specific stop-word lists.
- More explicit encoding selection for files that are not supported by the current reader.

The current word extraction method is based on a regular expression and is not designed to perform advanced linguistic analysis.

## Testing and Compatibility

The development notes report successful operation with:

- Python 3.7.3
- Python 3.14.10

The application uses Python's standard library, including Tkinter, `re`, `collections`, and `pathlib`. No third-party Python packages are required.

## Conclusion

The Text Analyzer developed from a basic word-counting exercise into a more practical desktop tool.

Its final feature set includes file selection, text statistics, default and custom word exclusions, a top-ten frequency list, double-click exclusion, and re-analysis of the selected file.

The project demonstrates how a small Python application can become more useful through incremental improvements. It also highlights the importance of accurate statistics, careful file handling, and user-friendly workflows.
