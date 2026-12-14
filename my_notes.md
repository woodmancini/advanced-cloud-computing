### bash command to delete all .venv folders starting from cwd:
```
find . -type d -name ".venv" -prune -exec rm -rf {} +
```

- find . : Starts the search in your current directory (.) and works its way down.

- -type d : Restricts the search to directories only (ignoring any standard files that might happen to be named .venv).

- -name ".venv" : Looks for folders with this exact name.

- -prune : Tells find not to look inside the .venv folders. This makes the command much faster and prevents "No such file or directory" errors that happen when find tries to search a folder it just deleted.

- -exec: Tells find to execute a shell command on the items it just matched.

- rm -rf: The standard Linux remove command. -r (recursive) is required to delete folders and their contents, and -f (force) ensures it doesn't pause to ask you for confirmation for every single file.

- {}: The placeholder. find automatically substitutes these curly brackets with the actual file paths of the .venv folders it discovered.

- +: The batch execution flag. This is a crucial performance optimizer. If you used a semicolon (\;) here instead of +, find would launch a brand new rm -rf process for every single folder it found. The + bundles all the discovered paths together and runs the command exactly once (e.g., rm -rf folder/one folder/two folder/three), which is significantly faster and uses less CPU.

### so, to find all .venv folders:
```
find . -type d -name ".venv"
```

### show only directories in cwd:
```
ls -d */
```

### double up single quotes to escape them in SQL strings:
```
'Gravity''s Rainbow'
```

### edit Git config file (Powershell):
```
git config --global -e
```

### and add new alias under [alias]
```
[alias]
    acp = "!f() { git add . && git commit -m \"$1\" && git push origin main; }; f"
```

### pull from upstream repo while defaulting to their (changed) versions of files       
```
git pull upstream main -X theirs
```

### bash curl command, GET request from specified url
- -H "accept: */*" means to accept any data type in return
```
curl -X GET "http://127.0.0.1:8000/books" -H "accept: */*"
```

### powershell version (just add curl.exe)
```
curl.exe -X GET "http://127.0.0.1:8000/books" -H "accept: */*"
```

### create new repo and link to github:
```
echo "# piazza-acc-coursework" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/woodmancini/piazza-acc-coursework.git
git push -u origin main
```

* -M (short for --move --force). Moves (renames) your current branch to the new name you provide. The capital -M forces the rename even if a branch named main already exists locally, overwriting it. (A lowercase -m will rename the branch safely without overwriting an existing one.)
* -u (or --set-upstream). Links your local main branch to the remote main branch. Because of this flag, you can simply run git push or git pull in the future without typing origin main every time.

### -s flag actually prints print() statements inside pytests
- (by default pytest hides stdout output)
```
python -m pytest --quiet -s
```

### conda stuff:
```
conda create --name myenv python=3.15
conda activate myenv
pip install -r requirements.txt
conda deactivate
conda install python=3.15
conda env list
```

### address of own computer port 8000
```
http://127.0.0.1:8000/
```

### run pytest suite
```
python -m pytest -q
```

### remove tracked files from git
```
git rm --cached path/to/your_file.db
git rm -r --cached __pycache__
```

### generate and get JWT_SECRET environment variable powershell
```
python -c "import secrets; print(secrets.token_hex(32))"
$env:JWT_SECRET = "paste-your-generated-value-here"
$env:JWT_SECRET
```
- secrets.token_hex(32) generates 32 random bytes, and converts to hexadecimal string (64 characters long)
- JWT string has format header.payload.signature where:
    - header is base64-encoded JSON specifying the algorithm
    - payload is base64-encoded JSON containing your data ({"sub": "user@example.com", "exp": 1732800000})
    - signature is the hash created with SECRET_KEY