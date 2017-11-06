Login

```bash
ssh [username]@energycomps.its.carleton.edu
```


Make a venv to install Python stuff.

```bash
python3 -m venv /tmp/demoenv
source /tmp/demoenv/bin/activate
pip3 install flask
```

Download a branch to the server repo

```bash
git fetch
git checkout flask
```

Test http requests

```bash
curl -i http://localhost:5000/
curl -i http://137.22.94.36:5000/
```

