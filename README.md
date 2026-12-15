# sniff - analyzing ipt competence profiles
![](assets/sniff.png)

(yes, I stole this graphics from Google)

## About
What are those juicy competence profiles of ipt folks hiding?

## Installation

### Prerequisites
- [mise](https://mise.jdx.dev) - installs the right python, [uv](https://docs.astral.sh/uv/) and pandoc for this project like a boss (`curl https://mise.run | sh` or `brew install mise`, then [activate it in your shell](https://mise.jdx.dev/getting-started.html#activate-mise))

### Set up the environment
1. Clone the repo
```sh
git clone https://github.com/Matstah/sniff.git
cd sniff
```
2. Install the tools (python, uv, pandoc) defined in `mise.toml`
```sh
mise trust
mise install
```
3. Install the python dependencies (including the German spaCy model) into `.venv` with uv
```sh
mise run setup   # same as: uv sync
```
With mise activated, the `.venv` is activated automatically whenever you `cd` into the project.

To add a dependency, use `uv add <package>` so `pyproject.toml` and `uv.lock` stay in sync.

If you are lame, you can also of course do everything with your system  
python installation, use your system pip, fuck everything up and end up in dependency hell.

### Getting started
#### Getting the data ready
Go download the competence profile folder from GDrive and put all the .docx  
files into the folder `~/competence_profiles`.

#### Running the notebooks
There is a **notebooks** folder holding all the jupyter notebooks with deeeeeeeep insights. Go run them:  
Start jupyter lab with
```sh
mise run lab   # same as: uv run jupyter lab
```