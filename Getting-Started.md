## Mac Pre‐Req

[Homebrew](https://brew.sh/) and associated development tools like [xcode](https://developer.apple.com/xcode/)

## Install

```bash
brew install python@3.11
brew install docker docker-buildx docker-compose kubectl kubectx
brew install colima
brew install --cask insomnia
brew upgrade --cask insomnia
```

## Using Containers

```bash
colima start --cpu 4 --memory 8 --disk 200
docker ps
colima stop
```

Fix Containers

```bash
colima stop
colima delete
```

## Virtual Environments

```shell
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-test.txt
```

Locally this repo uses a `.env` file. See [README](https://github.com/sunlao/py_sudoku_solver/blob/main/README.md) for more info.

## System Environment Variables

```bash
export PYTHONPATH={local repo path}/py_sudoku_solver/src:$PYTHONPATH
export PYTHONPATH={local repo path}/py_sudoku_solver/tests:$PYTHONPATH
```
