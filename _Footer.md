# Organize Tool for files and directories

A tool that sorts the files in a folder into directories based on file type and the first letter of the file name. It works on both Linux and Windows.

## What it does
- Sorts files by extension and by initial letter.
- Creates the directories it needs automatically.
- Saves time compared with organizing files by hand.

## Pages
- [Getting started](Getting-started)
- [How it works](How-it-works)
- [Examples](Examples)
- [FAQ](FAQ)
- [Contributing](Contributing)

## Getting started
1. Requirements: [Python version or other requirements]
2. Install: [how to get the tool]
3. Run: [command to run it on a folder]

## How it works
1. The tool reads the files in the chosen folder.
2. It reads each file's extension and first letter.
3. It creates a directory for each combination, such as `pdf_files_with_a`.
4. It moves each file into the matching directory.

## Examples
Before:
- report.pdf
- notes.txt
- apple.pdf

After:
- pdf_files_with_r/report.pdf
- txt_files_with_n/notes.txt
- pdf_files_with_a/apple.pdf

## FAQ
Does it work on Windows and Linux? Yes, both.
Can I undo the sorting? [answer]

## Contributing
Open an issue first to discuss changes, then send a pull request from a fork.