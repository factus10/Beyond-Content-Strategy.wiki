## Overview

The Pattern Finder tool is a Python script that scans web pages for specific patterns. It has two main functions:
1. **Link Pattern Search**: Find links on web pages that contain a specific text pattern in their URLs
2. **HTML Pattern Search**: Search the raw HTML of web pages for text or structure matching a regex pattern

This guide will help you install and use the tool effectively.

## Installation

### Prerequisites
- Python 3.6 or higher installed on your computer
- Internet connection

### Installation Steps

1. **Download the script**
   - Save the script as `pattern_finder.py` to your computer

2. **Install required libraries**
   Open a command prompt or terminal and run:
   ```
   pip install requests beautifulsoup4
   ```

3. **Create an input file**
   - Create a text file containing the URLs you want to scan
   - Add one URL per line
   - Save it (e.g., as `urls.txt`)

## Basic Usage

The script can be run from the command line with different options depending on what you want to search for.

### Command Format

```
python pattern_finder.py [--link-pattern PATTERN | --html-pattern PATTERN] URL_FILE OUTPUT_CSV [USERNAME] [--all-matches]
```

Where:
- `--link-pattern PATTERN`: Searches for links containing this text in their URLs
- `--html-pattern PATTERN`: Searches for this regex pattern in the HTML source
- `URL_FILE`: Path to a text file containing URLs to scan (one per line)
- `OUTPUT_CSV`: Path where the results CSV file will be saved
- `USERNAME` (optional): Username for basic authentication
- `--all-matches` (optional): Include duplicate matches on the same page

## Examples

### Example 1: Find links containing a specific pattern

To find all links containing "link.aspx" on the websites listed in urls.txt:

```
python pattern_finder.py --link-pattern link.aspx urls.txt results.csv
```

### Example 2: Find a specific HTML pattern

To find all instances of empty paragraphs with a non-breaking space paragraph before them:

```
python pattern_finder.py --html-pattern "<p>&nbsp;</p>\n<p></p>" urls.txt html_results.csv
```

### Example 3: Using basic authentication

If the websites require authentication:

```
python pattern_finder.py --link-pattern download.aspx urls.txt results.csv username
```

When you run this command, you'll be prompted to enter your password securely.

### Example 4: Include all duplicate matches

By default, the script only reports unique matches per page. To see all instances:

```
python pattern_finder.py --html-pattern "<div class=\"error\">" urls.txt errors.csv --all-matches
```

## Understanding the Results

The script creates a CSV file that can be opened in Excel, Google Sheets, or any spreadsheet application.

### Link Pattern Search Results Format
- **Column 1**: Source URL (the page that was scanned)
- **Column 2**: Matching Link URL (the link that contains the pattern)
- **Column 3**: Link Text (the clickable text of the link)

### HTML Pattern Search Results Format
- **Column 1**: Source URL (the page that was scanned)
- **Column 2**: Match Count (number of matches on the page)
- **Column 3**: Match (the actual text that matched the pattern)

## Advanced Usage Tips

1. **Regular Expressions**: When using `--html-pattern`, you can use the full power of Python's regular expressions:
   - Use `.*` to match any characters
   - Use `\s` for whitespace, `\d` for digits
   - Escape special characters with `\`

2. **Processing Large Numbers of URLs**:
   - For very large lists, consider splitting your URL file into smaller batches
   - The script shows progress as it processes each URL

3. **Finding Complex Patterns**:
   For complex HTML structures like nested divs, use the DOTALL flag in your pattern:
   ```
   python pattern_finder.py --html-pattern "<div class=\"container\">.*?<h2>Title</h2>" urls.txt results.csv
   ```

4. **Error Handling**:
   - The script will log errors in the CSV file with "ERROR:" prefix
   - Common errors include timeouts, access denied, or invalid URLs

## Troubleshooting

- **Script not finding expected matches**: Try running with `--all-matches` flag
- **Regular expression not working**: Test your regex on a small sample first
- **Authentication problems**: Verify your username/password and ensure the site uses basic authentication
- **Timeout errors**: Some sites may be slow to respond; increase the timeout in the script if needed

This versatile tool can help you quickly find patterns across multiple web pages, whether you're looking for specific links or HTML structures.