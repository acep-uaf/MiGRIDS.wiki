
* Install Docker
* Clone the repo
* Build a microgrids docker container
```
docker build . -t microgrids
```
* Start hacking using the docker as the run environment.  For example here is a run of `TestScripts/generateRunsSandbox.py`
```
docker run -it -v ${PWD}:/microgrids microgrids python3 /microgrids/TestScripts/generateRunsSandbox.py
```

