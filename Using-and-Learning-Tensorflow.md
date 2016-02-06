## 1. Installation

Tensorflow.org 에서 제공하는 Docker image (https://www.tensorflow.org/versions/master/get_started/os_setup.html#docker_install) 를 이용하여, windows에서 설치 후iPython notebook 으로 코딩

Docker win64 toolbox 설치

Windows 의 경우 default 로 boot2docker 로 연결

windows folder 연결을 위해 virtual box shared folder 이용. virtual box 메뉴에서 default image (boot2docker) 의 설정에서 shared folder 를 이름 Tensorflow, 경로 d:\Tensorflow 와 같이 설정. defalut image 에 접속하여 아래 명령으로 shared folder mount

    sudo mkdir /Tensorflow
    sudo mount -t vboxsf Tensorflow /Tensorflow

Docker image 로 virtual machine 생성 & 실행 (최초 실행시 다운로드) 
앞서 공유한 windows folder d:\Tensofrflow -> virtual box image /Tensorflow 를 Docker container 의 /media/disk 로 연결
(당연히 gpu 는 사용할 수 없음)

    docker run -dit -v //Tensorflow/:/media/disk -p 8888 -p 6006 b.gcr.io/tensorflow/tensorflow:latest

Virtual machine 실행. 그 전에 docker ps 로 docker-id 확인. 내 경우 d61845c08e04 였슴. 앞 세자리 정도만 입력하면 됨.

    docker exec -ti [docker-id] bash

/media/disk로 이동 후. iPython notebook (Jupyter) 실행 

    cd /media/disk
    ipython notebook --ip='*'

브라우저에서 notebook 폴더 연결. 포트 번호가 32770등 연결될 수도 있슴. docker ps 로 확인

    http://MYIP:8888/

ip 는 localhost 가 아닌 docker 의 virtual ip 로써 docker console 에서 확인 가능

    docker-machine ls



## 2. Basic Functions

matrix, constant 연산에 필요한 식들을 만들고, run 명령을 통해 한꺼번에 c 코드로 돌림.
Functional language 여서 operation (함수 e.g. 곱하기, 나누기) 를 variable 에 담을 수 있음.

state = state + 1 을 위한 예제

    import tensorflow as tf
    state = tf.Variable(0,name="counter")
    one = tf.constant(1)
    newValue = tf.add(state, one)
    update = tf.assign(state, newValue)
    initOp = tf.initialize_all_variables()
    with tf.Session() as sess:
        sess.run(initOp)
        print(sess.run(state))
        for _ in range(3):
            sess.run(update)
            print sess.run(state)

    # result
    0
    1
    2
    3



## 3. TensorBoard

코드에서 tf log write 할 경로를 정함. 내 경우 /tmp/tensorboard. 해당 경로에 events.out.tfevents.xxxx 와 같은 log event들이 저장되면 이것을 읽어 graph visualization 한다.

    writer = tf.train.SummaryWriter("/tmp/tensorboard", sess.graph_def)

해당 경로와 함께 아래 명령 실행

    tensorboard --logdir=/tmp/tensorboard

default port 가 6006 이라고 하는데, 처음 docker image 생성할 때 port 를 지정해도 잘 안된다.
그냥 docker ps 로 보이는 xxxx->6006 의 에서 xxxx 포트를 브라우저에서 입력. 내 경우 32771.



## Trouble shooting

a. 가끔 InteractiveSession 이 제대로 안닫혀 잘돌던 코드도 오류가 나는경우가 있다. 다시 open & close 하는 코드를 실행하고 돌리거나 kernel restart. ㅠ ㅠ

    sess = tf.InteractiveSession()
    sess.close()