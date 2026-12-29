# Python coursework · Student records and data analysis

These five assignments follow one question. If a student scores 85 in Python and 95 in Maths, how should a program store those marks and report the result? The first version calculates an average of **90**. The next three explore how to organise, save and reload the records. The final project looks at patterns across a sample class.

**[Explore the dashboard](https://github.com/Kabir0796/python-project-5)** · [Read the Python code](https://github.com/Kabir0796/python-project-5/blob/main/analytics_dashboard.py) · [View the tests](https://github.com/Kabir0796/python-project-5/blob/main/test_cli.py)

[![Charts from the eight-row demo showing subject averages, grade distribution, mark frequencies and semester comparisons](https://raw.githubusercontent.com/Kabir0796/python-project-5/main/docs/overview.png)](https://github.com/Kabir0796/python-project-5)

## Assignment guide

| Project | What to try | Main concepts |
| --- | --- | --- |
| [01 · Student register](https://github.com/Kabir0796/python-project-1) | Look up a grade by roll number | Loops, validation, linear search |
| [02 · Student profiles](https://github.com/Kabir0796/python-project-2) | Find the highest scorer and print a class summary | Dictionaries, tuples, sets |
| [03 · Report cards](https://github.com/Kabir0796/python-project-3) | Close the app and reopen a saved record | JSON, exceptions, file handling |
| [04 · Academic records](https://github.com/Kabir0796/python-project-4) | Follow a mark from a subject to a student report | Classes, composition, CSV |
| [05 · Performance dashboard](https://github.com/Kabir0796/python-project-5) | See how a missing score changes the results | pandas, NumPy, Matplotlib, Seaborn |

## Run the dashboard

With Python and Git installed, run these commands in a terminal. A virtual environment keeps the dependencies separate from other projects.

```sh
git clone https://github.com/Kabir0796/python-project-5.git
cd python-project-5
python -m pip install -r requirements.txt
python analytics_dashboard.py
```

Choose **1** for a summary, **2** for charts and **5** to exit. The demo generates eight sample records. It runs independently of the other four projects.

Each repository includes a small test suite. Run `python -m unittest -v` from its root directory. The tests work in temporary folders to keep local records untouched.
