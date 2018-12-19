Docker image development steps:

* Install Docker
* Windows users
  * Install WSL Ubuntu 18.04
  * Install docker within WLS environment
  * Connect WSL linux docker to the Windows Docker service
* Clone the repo
* Build a microgrids docker container
```
docker build . -t microgrids
```
* Start hacking using the docker as the run environment.  For example here is a run of `TestScripts/generateRunsSandbox.py`
```
docker run -it -v ${PWD}:/microgrids microgrids python3 /microgrids/TestScripts/generateRunsSandbox.py
```

---

Draft user instructions for using the tutorial data to test MicroGRIDS.
* install docker
* download tutorial data and unzip to LOCATION
* set environment variable MICROGRIDS_DATA=LOCATION
* create an alias for microgrids
  `alias microgrids='docker run -it -v $MICROGRIDS_DATA:/data -v ${PWD}:/pwd microgrids'`
* open (powershell) to the tutorial data
* run microgrids (set up an alias for microgrids docker run)

