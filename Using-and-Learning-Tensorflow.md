## 1. Installation

Tensorflow.org 에서 제공하는 Docker image (https://www.tensorflow.org/versions/master/get_started/os_setup.html#docker_install) 를 이용하여, windows에서 설치 후iPython notebook 으로 코딩

a. Docker win64 toolbox 설치

b. Windows 의 경우 default 로 MINGW 로 연결

c. Docker image 로 virtual machine 생성 & 실행 (최초 실행시 다운로드) //c//Users/User 에 local path 를 넣으면 된다고 하던데, 넣어도 제대로 동작하지 않았음. 그냥 아래처럼 입력하고, 외부 코드는 브라우저에서 upload 기능으로 올려서 씀.

    docker run -dit -v //c//Users//User/:/media/disk -p 8888:8888 b.gcr.io/tensorflow/tensorflow:latest-devel-gpu

d. Virtual machine 실행 (그 전에 docker ps 로 docker-id 확인. 내 경우 d61845c08e04 였슴)

    docker exec -ti [docker-id] bash

e. iPython notebook (Jupyter) 실행 

    ipython notebook --ip='*'

g. 브라우저에서 notebook 폴더 연결 

    http://MYIP:8888/

f. ip 는 localhost 가 아닌 MINGW 의 virtual ip 로써 docker console 에서 확인 가능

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

코드에서 tf log write 할 경로를 정하고 해당 경로와 함께 아래 명령 실행

    tensorboard --logdir=/path/to/log-directory

default port 가 6006 이라고 하는데, 처음 docker image 생성할 때 port 를 지정해도 잘 안된다.
그냥 docker ps 로 보이는 xxxx->6006 의 에서 xxxx 포트를 브라우저에서 입력

## Trouble shooting

a. 가끔 InteractiveSession 이 제대로 안닫혀 잘돌던 코드도 오류가 나는경우가 있다. 다시 open & close 하는 코드를 실행하고 돌리면 잘 됨.

    sess = tf.InteractiveSession()
    sess.close()