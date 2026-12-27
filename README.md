# Search Engine in C

A document search engine implemented in C as a collaborative project for the Data Structures and Algorithms II course at Universitat Pompeu Fabra (UPF), 2025.

The project combines document parsing, directed graphs, hash maps, inverted indexes, query processing and relevance ranking. Its performance is analyzed on four Wikipedia-derived datasets of different sizes.

## Academic context and authorship

Developed as a group project (Group 67). This repository preserves the original coursework, including student-developed code and the course-provided template, tests, datasets and reference materials. The original course requirement is to keep the repository private; do not make the coursework public or redistribute it without appropriate authorization.

## Project features

- Parsing and loading documents, including their titles, bodies and outgoing links.
- Representation of document links as a directed graph.
- Document ranking based on incoming links (in-degree).
- Processing multi-word queries and returning relevant documents.
- Query history and document selection.
- An inverted index using a hash map for word-based retrieval.
- Complexity analysis and runtime comparisons with and without the inverted index, including different hash map sizes.

The active CLI currently searches the default `wikipedia12` dataset. The alternative inverted-index experiment is included in the original `src/main.c` as a commented-out block.

## Architecture

| Component | Source files | Purpose |
| --- | --- | --- |
| Document parser | [document.c](src/document.c), [document.h](src/document.h) | Read and represent documents |
| Document graph | [grafs.c](src/grafs.c), [grafs.h](src/grafs.h) | Model links and calculate relevance |
| Inverted index | [hashmap.c](src/hashmap.c), [hashmap.h](src/hashmap.h) | Associate words with documents |
| Query engine | [query.c](src/query.c), [query.h](src/query.h) | Filter, display results and record search history |
| CLI | [main.c](src/main.c) | Program entry point |

## Repository contents

```text
search-engine-c/
├── src/
├── test/
├── datasets/
│   ├── wikipedia12/
│   ├── wikipedia270/
│   ├── wikipedia540/
│   ├── wikipedia5400/
│   └── crawler.py
├── docs/
│   ├── project-report.md
│   ├── exercise-list.pdf
│   ├── questions.pdf
│   └── original report figures
├── .github/workflows/unit-tests.yml
├── .vscode/
├── .gitattributes
├── .gitignore
├── Makefile
├── check-format.sh
└── README.md
```

- [.github/workflows/unit-tests.yml](.github/workflows/unit-tests.yml): continuous integration workflow for formatting checks and unit tests on push.
- [datasets](datasets/): original document datasets for testing the search engine.
- [src](src/): original C source and header files, including the course template example `sample_lib.c` and `sample_lib.h`.
- [test](test/): original unit-test runner `test.c`, sample library tests, hash map tests and test utilities.
- [Makefile](Makefile): build, run, test, formatting, debugging and cleanup commands.
- [docs](docs/): original project report, figures, exercise list and assignment questions.

### Datasets

| Dataset | Number of documents |
| --- | ---: |
| [wikipedia12](datasets/wikipedia12/) | 13 |
| [wikipedia270](datasets/wikipedia270/) | 271 |
| [wikipedia540](datasets/wikipedia540/) | 541 |
| [wikipedia5400](datasets/wikipedia5400/) | 5,401 |

All four original datasets and the crawler script have been preserved. Dataset filenames are retained because document identifiers and links depend on them.

## Project report and experimental analysis

The [original report](docs/project-report.md) (in Catalan) includes the component diagram, Big-O complexity analysis, graphs comparing search time with and without an inverted index, analysis of initialization and search times for different hash map sizes, and a proposed short/full-index improvement.

### Search time with and without an inverted index

![Original search-time comparison](docs/image-4.png)

The reported results illustrate the benefit of the inverted index for search performance. The proposed short/full-index design is discussed in the report, not presented as an implemented feature.

## Developer setup

The original template uses GCC, Make, GDB, Valgrind and clang-format.

### Linux

```bash
sudo apt update
sudo apt install build-essential
sudo apt install gdb
sudo apt install valgrind
sudo apt install clang-format
gcc --version
```

Originally, students were instructed to create their group repository from the course template using the group spreadsheet and [clone it with VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git#_clone-a-repository-locally). For this completed archive, extract or clone this repository and run the commands below from its root.

### macOS

Install [Homebrew](https://brew.sh/), then the required tools:
- [GCC](https://formulae.brew.sh/formula/gcc#default)
- [GDB](https://formulae.brew.sh/formula/gdb#default)
- [Make](https://formulae.brew.sh/formula/make#default)
- [clang-format](https://formulae.brew.sh/formula/clang-format#default)

The original course instructions also used the group repository template and VS Code clone workflow. Valgrind availability depends on the platform.

### Windows

Use [WSL with Ubuntu](https://documentation.ubuntu.com/wsl/en/latest/guides/install-ubuntu-wsl2/) and follow the Linux setup instructions in a WSL terminal.

The original repository template is designed for WSL on Windows; a native Windows build may require adaptation.

## Build and usage

From the repository root:

```bash
make r
```

The program displays `Welcome to the Search Engine!`, loads the default dataset and accepts interactive queries. Enter an empty line to exit.

### Unit tests

```bash
make t
```

When pushing to GitHub, the original workflow [.github/workflows/unit-tests.yml](.github/workflows/unit-tests.yml) runs formatting checks and unit tests. Results and logs are available in the Actions tab.

### Code formatting

```bash
make cf
make f
```

`make cf` checks formatting; `make f` reformats the source files and should only be used if you intend to change the original formatting.

### Memory leak checks

```bash
make v
```

### Debugging

```bash
make d
```

For debugging unit tests:

```bash
make dt
```

Useful GDB commands:

| Command | Purpose |
| --- | --- |
| `run` | Start the program |
| `backtrace` | View the stack trace |
| `up` / `down` | Move through the stack trace |
| `print x` | Inspect a variable |

### Clean temporary files

```bash
make c
```

## Validation

The original source compiled successfully with the existing Makefile and GCC's `-Wall -Wextra -Werror` flags. The existing `make t` target also passed in a separate temporary copy. Its test runner currently invokes the sample-library tests only, so this does not establish that the hash map tests or the entire search engine have been validated.

## Original course instructions — plagiarism disclaimer

- You **MUST NOT** look at anyone else's solutions, including previous year students and external tutors.
- You **MUST** make your repository private.
- You **MAY** discuss the assignments with other students, but you may not look at or copy each others' code.
- You **MUST** commit frequently to the repository (at least 1 commit per exercise).
- You **MUST NOT** share your code with other students even if they ask you to.
- You **MUST** add a link next to any code you copy from external sources.
- You **MUST NOT** ask other students for their project or fragments of their code.

## Original course reference — how to parse a document

The following is the original template example provided in the README. Its TODOs are part of that example, not a description of the completed source code.

```c
Document *document_desserialize(char *path) {
    FILE *f = fopen(path, "r");
    assert(f != NULL);
    
    Document *document = (Document *)malloc(sizeof(Document));
    
    char buffer[262144];
    int bufferSize = 262144;
    int bufferIdx = 0;
    char ch;

    // parse id
    while ((ch = fgetc(f)) != '\n') {
        assert(bufferIdx < bufferSize);
        buffer[bufferIdx++] = ch;
    }
    assert(bufferIdx < bufferSize);
    buffer[bufferIdx++] = '\0';
    document->id = atoi(buffer);

    // parse title
    // TODO

    // parse body
    char linkBuffer[64];
    int linkBufferSize = 64;
    int linkBufferIdx = 0;
    bool parsingLink = false;
    Links *links = LinksInit();
    
    bufferIdx = 0;
    while ((ch = fgetc(f)) != EOF) {
        assert(bufferIdx < bufferSize);
        buffer[bufferIdx++] = ch;
        if (parsingLink) {
            if (ch == ')') { // end of link
                parsingLink = false;
                assert(linkBufferIdx < linkBufferSize);
                linkBuffer[linkBufferIdx++] = '\0';
                int linkId = atoi(linkBuffer);

                // TODO add to links

                linkBufferIdx = 0;
            } else if (ch != '(') { // skip first parenthesis of the link
                assert(linkBufferIdx < linkBufferSize);
                linkBuffer[linkBufferIdx++] = ch;
            } 
        } else if (ch == ']') { // found beginning of link id, e.g.: [my link text](123)
          parsingLink = true;
        }
    }
    assert(bufferIdx < bufferSize);
    buffer[bufferIdx++] = '\0';
    
    char *body = (char *)malloc(sizeof(char) * bufferIdx);
    strcpy(body, buffer);

    // TODO
}
```
