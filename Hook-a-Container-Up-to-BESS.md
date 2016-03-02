Start up a container

    $ docker run --name=test_container --tty=false -d --net=none your_docker_image_name > /dev/null


To build the idle image, grab the source from ____, then

    $ make
    $ sudo docker build -t idle .
