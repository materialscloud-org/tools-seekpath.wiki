Welcome to the tools-seekpath wiki!


## Notes on releases
To make a new release
- change version in `compute/seekpath_web_module.py`
- check that the automatic build works correctly on [DockerHub](https://hub.docker.com/repository/docker/materialscloud/tools-seekpath/tags?page=1)
- add a git tag and push it (a tagged docker image will be created on DockerHub), making sure the commit also appears in master

