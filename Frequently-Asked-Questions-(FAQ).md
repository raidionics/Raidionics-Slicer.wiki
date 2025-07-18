Docker test resources are available [here](https://github.com/raidionics/Raidionics-models/releases/download/v1.3.0-rc/Samples-RaidionicsRADSLib-DockerTest.zip)

Extract the downloaded data and copy the folder name (i.e., </path/to/TestCase-Docker>).

In a terminal, please run:
`docker run -v </path/to/TestCase-Docker>:/workspace/resources -t -i --ipc=host --user $(id -u)  dbouget/raidionics-rads:v1.3-py39-cpu -c /workspace/resources/data/rads_config.ini -v debug`