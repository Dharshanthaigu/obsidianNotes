
DSA 
1. # Contains Duplicate
		Pseudocode 
		-> check if the array of element has numbers or not
		-> while working in the python i need to create a variable as a "Set()"
		-> for  loop while create a temporary variable to store as element check with the array of element 
		-> check "if condition" to where temporary variable took one element in array and check the other element in the array of element 
		-> if the condition satisfies return "True"
		-> seen is a set to store the last checking number in a temporary variable 
		-> in the line of for loop , return "False"
 Code :

class Solution:  
def hasDuplicate(self, nums: List[int]) -> bool:  
seen = set()  
  
for num in nums:  
if num in seen:  
return True  
seen.add(num)  
  
return False

2. Anagram 
 code : 
 
 class Solution:

    def isAnagram(self, s: str, t: str) -> bool:

        if len(s) != len(t):

         return False

        count = [0] * 26

        for i in range(len(s)):

            #every order of ascii code checking the

            count[ord(s[i]) - ord('a')] += 1

            count[ord(t[i]) - ord('a')] -= 1

        return count == [0] * 26


##Actual Code Work :

Initially, I have been having an issue to set up the folder access. Then I have tried everything in the VS Code and created a folder altogether, and it is fine. So then I came to an understanding, opened the Ubuntu prompt or command line, then I have created the text file. Then I added, when entering into that, then I have added CD project, everything that I have been entered into that particular folder name. Finally, I added "code ." . So, since I added, I can able to open the VS Code on the particular folder.

Then I added git init. So once it has been added, I created in the sidebar .gitignore. Well, in the git ignore, I added some of the root files, which is need to be ignored while pushed to the GitHub. After doing that, I created a virtual environment with a bash code.

Bash : python -m venv .venv

Active the code

# Windows

.venv\Scripts\activate

create a package skeleton

Bash

mkdir -p src/textmood_lite tests

touch src/textmood_lite/__init__.py src/textmood_lite/core.py src/textmood_lite/cli.py tests/test_core.py

touch README.md pyproject.toml

Added the code in pyproject.toml (check in the vs code)

Then it has created the already created inside the source file, whatever the folder name, like here, the text mode hyphen lit. It has been created and there is a three different files I need to fill the content in whatever in the details. core.py, __init__.py, cli.py.

smoke test

created the file as tests/test_core.py

added the three sample things but while testing similar function has been failed while trying to use it

Git add & commit

Now move to VS code

in Terminal under Ubuntu

pip install black ruff mypy

fill the content in pyproject.toml

again in the terminal run

pip install -e ".[dev]"

Include some content in the pyproject.toml

Now try to run the command

black .

ruff check .

mypy src

I have faced an error

Warning: Python 3.14 cannot parse code formatted for Python 3.15. To fix this: run Black with Python 3.15, set --target-version to py314, or use --fast to skip the safety check. Black's safety check verifies equivalence by parsing the AST, which fails when the running Python is older than the target version.

reformatted /home/dharshan/projects/textmood-lite/app.py

reformatted /home/dharshan/projects/textmood-lite/src/textmood_lite/__init__.py

reformatted /home/dharshan/projects/textmood-lite/src/textmood_lite/cli.py

reformatted /home/dharshan/projects/textmood-lite/tests/test_core.py

reformatted /home/dharshan/projects/textmood-lite/src/textmood_lite/core.py

All done! ✨ 🍰 ✨

5 files reformatted.

I001 [*] Import block is un-sorted or un-formatted

--> src/textmood_lite/cli.py:1:1

|

1 | / import sys

2 | | from .core import dominant_mood

| |_______________________________^

|

help: Organize imports

Found 1 error.

[*] 1 fixable with the `--fix` option.

pyproject.toml: [mypy]: python_version: Python 3.9 is not supported (must be 3.10 or higher)

src/textmood_lite/core.py:33: error: Argument "key" to "max" has incompatible type overloaded function; expected "Callable[[str], SupportsDunderLT[Any] | SupportsDunderGT[Any]]" [arg-type]

then i fixed the code in toml

[tool.black]

line-length = 88

target-version = ["py39"]













#draft work 

Project : 

 1. create an empty repository in Github 
 2. generate the files , open PR to branch ( generate the branch and commit to the real file)
 3. configure the repo setting in Github eg: PyPI secrets , user access etc

  Tools : 
  cookiecutter --> framework
Jinja --> used by cookiecutter
Github CLI 
pytest-dev/pytest -xdist --> 

Jinja 
--> simplest form of list and string value with simple code 
Cookie cutter (Fast API)
--> project name , domain name and create a backend and frontend as well 
--> project slug 

#Starting the project 

create a cookie cutter file in ubuntu 
run vs code terminal with "-m venv venv"
source "venv/bin/activate"
pip install cookire cutter
cookiecutter.json

repo_name in json file 
create a folder as jinja with a name cookiecutter.repo_name

#firststep 
in Github in create a new fork create a new repository couldn't able to create a fork
copy and place the all the docs file in the cookiecutter_repo_name
./ --verbose 
project name 
cookie cutter template 
TEST PYI Token add as jinja expression as {{% raw %}}

I neeed to add 
python gitignore in gtihub take those and add in gitignore

#files and folders
pre-commit config.yaml 
pyprojecy .toml 
run.sh 
Makefile 
version.txt 

in the src --> example.pkg 
test state into

--> publis h the package in pypi 

python languageserver :pylance 
python analysis complete functionparents : true 

#.vscode
extension.json
setting.json

#next step 
create a pip install --editable './[dev]'
In src 
--> example.pkg 

#next 
lint 
testing the lint and it cause the issue so need to fix it 

#next 
pre-commit 
repo name not in the github ( need to add that)

#next 
run .sh 
add the pip install the pip --upgrade pip
pip install the cookiecutter

#next 
sample repo name -> git 
cd $(ls)
git init 
git add --all
git branch -M Main 
git commit -m "feat : generated sample project with pyt"

#next 
extension.json --> check the recommendation 

pre-commit-config.yaml

#next 
testing the makefile 
create test fike 
test_generate project.py

-> check assert false 

bash comment has been failed in test project why fix it  
if there is an issue cookiecutter help 

sample test repo

#next 
black formatt

can we successfully cookiecut our template 

another file test_makefile.py
-> linking passes , test pass, install succeeds 

setup :
--> generate a project using cookiecutter 
--> create a virtual environment and install project dependencies 

test :
--> run tests 
--> run listing 

cleanup / teardown :
-> remove the vitual environment 
-> remove generate project 

pytest fixture 
create a projecy file 
run the  pytest in terminal of test_makefile.py
scope session 

#next 
test_generate project
create another fixture project and add template value 
where the project has generate checking the cookiecutter 
yield generated project_repo_dir

#next 
 shutil.rmtree(path=genearted=repo_dir)

pytest.fixture(scope="function")

 #next 
 extract files 
 create under the test folder 
 -> utils ---> project.py 
 -> const.py in utils 
 -> confteset.py 
run the test again test
 
 copy and use the import content to test_generate_project.py 

#next 
pytest fixtures 

 execute : 'cookiecutter <template directory > ...'
assert project_dir.exists()

pytest_plugins to the fixture in conftest 
























