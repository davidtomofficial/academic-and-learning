# Vowel counter (midtermB)

[Back to the collection](../../../../../../README.md#coursework) · CSN CS 135 · 2023

This C++ program counts vowels in a text file and reports their share of all characters excluding whitespace. It distinguishes unreadable files, blank input and text with no vowels.

[Read the counter](midtermB.cpp) · [Sample text](test0.txt)

<details>
<summary>Historical project notes and setup instructions</summary>

These are the original course notes. Follow your course’s academic integrity policy.

# midtermB

> **Collection snapshot.** Original dates and learning claims below are historical. See the [source manifest](../../../../../../SOURCE-MANIFEST.json) and [coverage notes](../../../../../../RIGHTS-AND-PROVENANCE.md#material-retained-in-reference-archives).

> Historical educational example. See the [repository overview](../../../../../../provenance/cpp-examples/README.md) for context and current documentation status.

This program is an demonstration of the skills learned with C++ that will count the vowels from a text file and write a
message to the terminal

Notable features include:
  - proper code documentation
  - input verification
  - file streams
  - selection statements
  - counting of vowels
  - and an appropriate output based on the validity of the program's operation.

# File descriptions
- Vowel Counter: midtermB.cpp

- Test Files:
    - test0.txt (empty file)
    - test1.txt (no vowels)
    - test2.txt (mix of vowels)
    - t8.shakespeare.txt (book)

- Due to the size of the file I have omitted it from the repository.  Please feel free to download a book to test the
  program at:
    - https://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt

       - Open a web browser to download
       - **or**
       - Use the linux command: "$ wget https://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt"

## Getting Started

Clone/download the files and any dependencies for your project then compile and run the programs using the linux command:
  - "$ c++ $CXXFLAGS midtermB.cpp -o midtermB"
  - "$ echo [file.ext] | ./midtermB"

### Prerequisites

In order to run any C++ based programs you must first have installed C++ and its dependencies on a device that can compile
and run the program.  You can install the appropriate software many ways:
1. Visual Studio
2. Geany
3. Repository: Most if not all linux distros have a repository containing the necessary software that can be accessed using the
   below example commands (more information can be found by accessing the manual/help page for your operating system):
   - For Debian/GNU Linux:
         - "$ sudo apt install build-essential"
   - RHEL
         - "$ sudo dnf install build-essential"

Occasionally programs may require dependencies; the easiest way to properly install them is by searching GitHub repositories
and cloning/downloading the appropriate files for your project.  This can be done in:
    - a web browser
    - **or**
    - through the "git clone ssh://git@github.com/[username]/[repository-name].git" command
Once downloaded, import the library and restart your IDE.

### Example installation
1. Download the appropriate dependencies and software
2. Install as needed
3. Import any libraries/dependencies for your project (most projects will state this in the first few lines)
4. Clone the files from the repository
5. Upload the code to your device (laptop, Desktop, etc.).
6. Contribute to further developments.
7. Repeat as needed

</details>

## Contributing

For questions or corrections, email David Tom at [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com).

See the repository-local [contribution guide](../../../../../../provenance/cpp-examples/CONTRIBUTING.md) for reporting issues and submitting focused pull requests while preserving the educational context.

## Authors

* **David Tom** - *Initial Work* - [davidtomofficial](https://github.com/davidtomofficial)

The [source manifest](../../../../../../SOURCE-MANIFEST.json) records original revisions and paths. Full original history remains in the reference archives. Additional authors and course-provided material remain credited in their respective files.

## License

See the [repository licensing notes](../../../../../../provenance/cpp-examples/README.md#license) for the retained GNU GPL version 3 statement, existing file-specific notices, and the scope clarification still needed before adding local license documentation.

## Acknowledgements

* A big thanks to any and all contributors, no matter how big or small the contribution it all helps.
