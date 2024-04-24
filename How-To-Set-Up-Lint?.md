### Install Lint in particular App
1. Go to virtual Environment of Bench
```
$ source ./env/bin/activate
```

2. In terminal, Go To App
```
$ cd apps/frappe
```
<img src="https://github.com/ashish-greycube/help/assets/155966160/9de6e3e3-325d-46f2-bb29-18a35fb7ac6e" width="60%">

3. Install pre-commit package manager using pip:

   ~/v15-develop/apps/frappe
```
$ python -m pip install install pre-commit
```

4. Install the git hook scripts

```
$ pre-commit install
```
<img src="https://github.com/ashish-greycube/help/assets/155966160/069dc6b6-fb7f-4bff-b667-da194dcc363f" width="60%">


This will configure a git pre-commit hook which will ensure that your changes pass bare-minimum style/correctness requirements for accepting the changes.

5. When committing changes, the pre-commit tool automatically formats your code, detects errors, and correct them.

```
git add .
```
```
git commit -m "Add Commit"
```
<img src="https://github.com/ashish-greycube/help/assets/155966160/b38fe4c4-37c6-4ea9-b32d-4f590b676fe0" width="60%">
