# Book cipher exercise (pa08)

[Back to the collection](../../../../../../README.md#coursework) · CSN C++ · 2023

This C++ file processing exercise uses arrays to organize records and look up characters in a reference text. The public files include sample messages and the program, while the reference book remains in the archive.

[Read the C++ source](pa08.cpp) · [Sample input](pa08-CodedMessage0.txt)

<details>
<summary>Historical project notes and setup instructions</summary>

These are the original course notes. Follow your course’s academic integrity policy.

> **Collection snapshot.** Some original files remain in the reference archive (1 mapped file); this snapshot may not build or run. Original dates and learning claims below are historical. See the [source manifest](../../../../../../SOURCE-MANIFEST.json) and [coverage notes](../../../../../../RIGHTS-AND-PROVENANCE.md#material-retained-in-reference-archives).

# pa08

> Historical educational example. See the [repository overview](../../../../../../provenance/cpp-examples/README.md) for context and current documentation status.

This programming assignment is a demonstration of the skills learned with C++ that will decrypt a message from a book cipher
by descrambling a file containing a key and write the hidden message on screen.

Notable features include:
  - proper code documentation
  - functions
  - arrays
  - input verification
  - file streams
  - selection statements
  - and an appropriate output based on the validity of the program's operation.

# File descriptions
- Book Cipher Program: pa08.cpp

- Test Files:
    - Wizard_of_Oz.txt (book - cipher text key)
    - pa08-CodedMessage0.txt (coded message)
    - pa08-CodedMessage1.txt (coded message)
    - pa08-CodedMessage2.txt (coded message)
    - pa08-CodedMessage3.txt (coded message)

## Getting Started

Clone/download the files and any dependencies for your project then compile and run the programs using the linux command:
  - "$ c++ $CXXFLAGS pa08.cpp -o pa08"
  - "$ echo [codedMessage.ext] [cipherTextKey.ext] | ./pa08"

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
