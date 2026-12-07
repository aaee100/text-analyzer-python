# Text Analyzer (Python + Tkinter)

![Python](https://img.shields.io/badge/Python-3.7-blue)
![GUI](https://img.shields.io/badge/GUI-Tkinter-green)
![Data](https://img.shields.io/badge/Dependencies-None-orange)

## About the Project

Text Analyzer is a desktop application built with Python and Tkinter for analyzing text files.

The application reads a selected `.txt` file and displays basic statistics, including line count, total word count before exclusions, filtered word count, and character count.

It also identifies the ten most frequently used words while allowing users to exclude common English words and define their own exclusion list.

The application remembers the last selected file, so users can adjust their exclusions and re-analyze the same file without selecting it again.

## Screenshots

### Main Window

![Main Window](screenshotsmain-window.png)

## Features

- Select and analyze `.txt` files.
- Count lines in a text file.
- Display the total word count before exclusions.
- Display the filtered word count after exclusions.
- Count characters in the original text.
- Display the top 10 most common words after exclusions.
- Automatically exclude common English stop words.
- Add custom words to the exclusion list.
- Double-click a word in the results list to add it to the exclusion list.
- Re-analyze the last selected file without reopening the file dialog.
- Read UTF-8 and UTF-16 text files using supported Unicode encoding formats.
- Display an error when the selected file cannot be decoded using the supported encodings.
- Simple offline desktop interface.

## Technologies Used

- Python 3.7+
- Tkinter and ttk
- Regular Expressions (`re`)
- Collections (`Counter`)
- pathlib

## Requirements

- Python 3.7 or newer.
- Tkinter, which is normally included with standard Python installations.

No external Python packages are required. The application uses only Python's standard library.

## Project Structure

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

The application creates the `data` directory automatically when it starts. The sample text file is optional and can be used for testing.

## Installation

1. Clone this repository.
2. Open the project in your Python IDE.
3. Run the application

```bash
python text_analyzer.py
```

4. Click Select Text File.
5. Choose a `.txt` file.
6. Review the statistics and top ten words.

## How It Works

### 1. Selecting a File

Click Select Text File to open the file dialog and choose a `.txt` file.

The application displays the selected filename and analyzes its contents.

### 2. Reading the File

The application attempts to read text files using

- UTF-8 with BOM support `utf-8-sig`
- UTF-16 `utf-16`

If neither encoding works, the application displays an error asking the user to save the file using UTF-8 encoding.

The application does not use Latin-1 as a fallback because Latin-1 can decode almost any byte sequence, potentially producing incorrectly interpreted text without reporting an error.

### 3. Counting Words

The application extracts words using a regular expression

```python
re.findall(rbw+b, text.lower())
```

The text is converted to lowercase so that words with different capitalization are counted together.

### 4. Excluding Words

A predefined collection of common English words is excluded automatically.

Users can also enter their own words in the exclusion field, separated by commas.

For example

```text
you, your, ai, like
```

The application combines the custom words with the default stop words and removes them before calculating the filtered word count and word frequencies.

### 5. Understanding the Statistics

The application displays four statistics

- Lines The number of lines returned by Python's `splitlines()` method.
- Words (all) The total number of words extracted before exclusions.
- Words (after exclusions) The number of words remaining after default and custom exclusions.
- Characters The length of the original text, including spaces and punctuation.

The distinction between the two word counts is important. The filtered count does not represent every word in the original document.

The top ten words are calculated using only the words remaining after exclusions.

### 6. Re-analyzing the Selected File

After a file has been analyzed, the Re-analyze File button becomes available.

Users can change the exclusion list and click this button to update the results without selecting the file again.

The application remembers the last selected file path during the current session.

### 7. Double-Clicking Words to Exclude Them

Users can double-click a word in the top-ten list to add it to the custom exclusion field.

After adding the word, click Re-analyze File to refresh the statistics and frequency list.

This makes it easier to refine the analysis without typing every unwanted word manually.

## Testing

The development version was tested with

- Python 3.7.3
- Python 3.14.10

Suggested checks

1. Analyze a UTF-8 text file containing accented characters.
2. Confirm that the total word count is greater than or equal to the filtered word count.
3. Add a custom exclusion and re-analyze the file.
4. Double-click a word in the top-ten list and confirm that it is added to the exclusion field.
5. Test a UTF-16 text file with a byte order mark.
6. Test an unsupported encoding and confirm that an error is displayed.

## Future Improvements

- Add sentence and paragraph counting.
- Calculate average word length.
- Estimate reading time.
- Display a word-frequency chart.
- Export analysis results to CSV.
- Support additional text-based file formats.
- Add language-specific stop-word lists.
- Improve word recognition for contractions and hyphenated words.

## License

This project is available for learning and personal use. Add a license file if you intend to distribute it under a specific open-source license.
