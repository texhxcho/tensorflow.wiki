Welcome to the tensorflow wiki!

## 인공지능
- 인공지능이란
- rationality(합리성)
- AI풀고자 하는 문제들
- 접근방법
  - Perception
  - Statistical
- Tools 

## 기계학습
- 인공지능의 한분야
- 정의
  - 
- 학습방법
  - Supervised Learning : 소위 레이블이 있는 데이터를 학습하는 것
  - Unsupervied Learning : 정답없는 데이터로만 학습
    - 몇개로 그룹으로 나눌지를 정하지 않는것
  - Reinforcement Learning

## 딥러닝
- AI > ML > DL
  - Representaion Learning : 표현형 학습
- 특징
  - 표현형 학습
    - 특징(feature)을 계층적(hierarchically)으로 자동학습
- 최근 딥러닝이 각광받게 된 이유
  - BigData 가 확보되었기 때문에
  - GPU(Graphic Precessing Unit)
  - 각종 알고리즘의 진보

## Neural Network
- Universal Approximators

## 실습
- jupytor > termimal 에서 아래 실행
~~~
cd /mnt/elice
wget http://data.snu.ac.kr/class/sk.tgz
tar zxvf sk.tgz
~~~

## Deep Learning
- 와인비유 : layer 가 많으면 신호전달이 않되서 학습이 않된다
  단순하게 바로 옆에쪽에 전달-전달 하면 된다

## Learning Paradigms
- classificatin 남자/여자, 개/고양히 구분
- regression 오늘 내일 주식 예측
- 강화학습 : 게임 등

## Error
- 문제 정답과 output 사이 차이를 줄어갸는 것
- point 로 계산하고 평균을 냄
- Two type of error
  - training error
  - test error(out of sample error 와 유사)

## Noise

## Feasibility of Learning
- Eout(g) == Ein(g)
- generalization, Approximation
- 오버피팅이 되면 모델을 단순화
- 과적합되서 잘 예측이 않되면 모델을 좀더 복잡하게 하거나 옵티마이저를 바꿔야 한다

## Deep Feed Forward Neural Network

## TensorFlow
- Data 단위 : tensor -> 다차원 배열
- Computational Graph
  - loss function 을 정의하면 연산의 순서를 그래프로 노드화 한 것으라고 보면됨 : 이 Tensor 가 Flow 되는 것
  - forward propagation : input 값을 compute 하는 function
  - backward propagation : 학습하고자 하는 것의 gradient 를 구하는 것
- placeholder : graph 에 값을 넣어주는 통로
- Variables : 학습할 파라미터

## 실습
- anaconda 로 jupyter 실행

## Optimaization
- loss function 을 최소화할 Variable 을 찾는 것

## One-hot Labels
- 0~9 사이의 값중 한개를 1로 표시

## Softmax Classification
- 이 벡터에다가 각각 exponetial 을 씌운후 exponetial 합으로 나눠준다, 즉 전체합이 1로 되도록, 확률형태로 나타낸다

## Cross Entropy
- log probability 를 maximize 한다, - log P 를 minimize 한다


## MNIST 실습

## Reqularization for Deep Learning
- 정의
  - training data 가 아니라 실제 test data 결과를 잘 맞추게 하자
  - 머신러닝 Model 에 변형을 가한다.
  - training error 가 높아질수 있다.
  - 학습시 overfitting : 모델이 너무 복잡해서 일반화가 않되는 경우 발생, 즉 test 실측 데이터(않본데이터)가 잘 않맞음
- Parameter Norm Penalties
  - model capacity : 모델이 얼마나 복잡한 일을 할수 있나?, 모델의 복잡도를 나타냄
  - loss 함수(Training Error)에 Weight 가 너무 커지는 것 막자
  - 알파 * 오메가(세타) 를 더함, L1 은 ||W||, L2 Norm 은 1/2||W||^2
  - 7차원 등의 복잡한 모델자체가 단순화 되는 효과가 있다
  - 생각보다 L1 Norm 이 많이 쓰이는데, feature selection 이 쉬워진다
  - L2 Norm 의 경우 feature 값이 0.001 이런게 있기 때문에 반면 L1 Norm 보다는 feature selection 이 어렵다

## Dataset Augmentation
- 머신러닝 좋게 하려면 않본 데이터를 없게 만드는 건데, 즉 최대한 많이 보면 성능이 좋아진다
- fake data 를 넣어주는 기법임
- 예) 1개 이미지를 가지고 뒤집고, 색감 변경 등을 해주는 방법

## Early Stopping
- 학습을 반복하다 보면 Training Error 가 계속 줄게 되는데, 반대로 Test Error 는 올라가게 된다
- 즉, 모델복잡도가 올라가면서 Overfitting 되는 것이다.
- Training Error 와 Test Error 를 둘다 모니터링하다가 Validation Error 가 갑자기 증가하는 지점에 Model 학습을 멈춤
- 굉장히 일반적인 기법이고 쉽게 적용가능한 기법이다
- 다른 기법과 동시에 사용가능하며, 학습시간까지 감소시킬수 있다

## Early Stopping 과 Weight Decay
- 이 2개는 매우 밀접한 관계가 있다
- Weight Decay = L2 Norm
- L2 Norm 을 적용한 거나 Early Stopping 한거나 결과가 굉장히 같을 수 있다

## Parameter Tyning and Prarameter Sharing
- 

















## 모르겠는 단어
- bais : http://bywords.tistory.com/entry/번역-유치원생도-이해할-수-있는-biasvariance-tradeoff
- epoch : 데이터가 너무 큰 경우 minibatch 나누는데 하다보면 다 읽는데 그때 1 epoch 이라고 한다.
- activation function : 활성함수라고도 하며, 일반적으로 학습시키는 함수 f 를 가르킴
- sigmoid
- rectifier(ReLU)
