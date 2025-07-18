
`docker run -v </path/to/TestCase-Docker>:/workspace/resources -t -i --ipc=host --user $(id -u)  dbouget/raidionics-rads:v1.3-py39-cpu -c /workspace/resources/data/rads_config.ini -v debug`