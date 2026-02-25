# Problem Solving with Python — Chapter 14: The Dream of Bug Fixing

This repository contains the chapter and active-learning exercise code associated with this chapter in the book *Problem Solving with Python: Using Computational Thinking in Everyday Life* by Michael D. Smith (2026), which is available from [MIT Press](https://mitpress.mit.edu/9780262383677/problem-solving-with-python/) and [Amazon](https://www.amazon.com/Problem-Solving-Python-Computational-Thinking/dp/0262552841/).

## Getting started

You will need:

- an integrated development environment (IDE)
- Python 3.10 or newer
- `pip` (usually included with Python)

If you need help getting started with an IDE, please read [my short introduction to "Understanding and Selecting an IDE"](https://ctps.io/select_ide.html).

## Cloning this repository

If you're using GitHub Codespaces, click the green "Code" button on this repo's page, select the tab "Codespaces," and click the "Create codespace on main."

Otherwise, in your IDE's terminal window, type the following commands:

```bash
git clone https://github.com/pswp-book/chap14.git
cd chap14
```

## (Optional) Create and activate a virtual environment

```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

## Install dependencies

```bash
pip install -r requirements.txt
```

If there is no file `requirements.txt`, the code in this repository uses only the Python standard library.

## Reporting issues

If you find a problem in this chapter’s code (typo, bug, or mismatch with the book):

1.  Check the issues for this repo to see if it’s already reported.

2.  Open a new issue and include:
    *   The chapter number and section title (e.g., “Chapter 5, The game loop”)
    *   The filename, line number(s), and a short description of the problem.
    *   If something's wrong with the code's execution, please describe how you ran the program and the exeuction result.

## Short description of the repo's files

`analyze.py`: A script that allows us to easily apply an analysis
function to a function (possibly coupled with a function input) that
we'd like to analyze. This tool automates the work we'll do over and
over again in this chapter.

`our_tools.py`: Two utility functions used in `analyze.py`, which
take the name of a function (as a string) and return a string
containing the source code for that function. These functions expect
that the name of the function is the same as the name of the module
in which you can find the function.

`hello.py`: A script containing a hello-world-like function
and two ways to create a string of that function.

`hellu.py`: The same hello-world-like function found in `hello.py`
except this version contains a syntax error (i.e., the string
literal in it isn't terminated correctly).

`contains_dquote.py`: A script containing a simple decision function
that answers yes if its input string contains a double-quote character.

`read_story.py`: A script containing another simple decision function
that answers yes if its input string is under 20 lines long.

`string_bug.py`: A script containing a decision function that assumes
its input string is the source code of a function and analyzes that
code looking for string literals with unmatched double-quote character
deliminters. If it finds one, it returns `"Yes"`.

`yes.py`: A script containing a trivial decision function that always
returns `"Yes"`.

`yep.py`: A script containing a modified version of the `yes` function.
This function includes a backdoor, which when triggered prints the
function's inputs.

`yex.py`: A script containing yet another modified version of the
`yes` function, except this version hides an infinite loop behind
an if-statement.

`yes_on_self.py`: A script of a decision problem involving a function
we haven't written (i.e., we know only its behavior) and self-analysis.

`trouble.py`: A script that inverts the output of the decision
function `yes_on_self` to produce a program that cannot exist.
