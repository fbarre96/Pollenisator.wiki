On each worker you want to start

`$ cd ~/Pollenisator/worker`

# Docker Installed

If the mongo database runs on localhost you have to run in the worker directory

```$ docker run --net=host -v `pwd`/../:/home/Pollenisator/ -ti pollenisator /bin/bash```

```$ ./startWorker```

Otherwise, use those commands:

```$ docker run -v `pwd`/../:/home/Pollenisator/ -ti pollenisator /bin/bash```

`$ cd Pollenisator && ./startWorker`

# Manually installed tools

Just start celery using

`$ ./startWorker.sh`