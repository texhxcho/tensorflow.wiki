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


***
1일차 오후 강의 시작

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
- 어떤 도메인 날리지가 풍부한 경우, 2개 parameter 는 동일하게 변해야 정상이라고 판단되는 경우
  - 2개의 (param1 - param2)^2 을 최소화
- CNN 에서는 w1, w2, w3 가 동일한 걸 사용하는 특징이 있다
  - Ex) 사진을 약간 돌린 경우
  - 어느 위치의 Weight Vector 가 있다면 그걸 다른쪽에서도 동일하게 사용하면 feature 를 쉽게 찾을수 있다
  - 이럴때 장점도 많다. 학습시간도 줄고 메모리 사용도 줄고 ... 등등등

## Sparse Representations
- Neural Network 의 장점이 feature 를 자동으로 뽑아내는 것인데, feature 자체를 sparse 함으로써 feature 를 줄이는 방식
- hidden layer 의 L1 Norm 이다 -> 그 Vector 의 Node 가 0 이 되면서 sparse 하게 되면서 해석도 쉬워진다

## Bagging
- bootstrap aggregating : 여러모델을 합치는 기법
- 아이디어는 뭐냐면? 여러 모델을 각각 만든다음 각각 모델을 실행한 다음 많은 모델이 실행한 결과를 내보내는 방식(앙상블)
- Layer 수를 다르게 한다거나 Node 수를 다르게 한다거나 등등
- 그럼 average 하면 잘되냐? 궁금
  - 모델의 경우 잘하는 부분이 있고 못하는 부분이 있는데, 못하는 부분이 상쇄가 되는 현상이 있다
- ensemble predictor 를 어떻게 만드냐면?
  - 수식이라 어렵버 ㅜㅜ
- 이미지 100장이 있으면 랜덤하게 이미지를 100장 뽑고(중복될수 있다) 이걸 k 개 모델을 만든다
- 어떤 데이터는 누락될수도 있고 어떤 데이터셋은 중복될수도 있다
- 도대체 왜하냐?
  - 9, 6, 8 이미지의 경우 위에 동그라미가 있다고 8 이라고 할수 있나? 9 도 위에 있는데~ 그럼 아래 동그라미가 있다고 8 이라고 할수 있나? 6도 있는데
  - 즉 각각의 모델이 잘하는 부분이 더 효과를 보는 방식임

## More on Model Averaging
- minibatch 를 어떻게 짜르느냐
- hyperparamiter
- 경진대회 우승하는 건 ensenble 을 잘하는 것으로 나온다 ex) Random forest

## Dropout
- Base Network 기본 노드에서 0.5 확률로 node 를 제거해 나감, 그리고 그 각각을 하나의 모델로 보고 이 모든 조합을 모델로 보고 그 결과를 앙상블함
- 이러면 문제점이 뭘까? 경우수가 너무 많아 진다
- underlying 해서 몇몇 모델은 제거해서 효율화함
- 구현은 간단함 : drop hyperparameter 0.5 의 확률로 제거한걸 학습함, 단 중요한게 Weight 들은 sharing 된다
- 제거했음에도 불구하고 좀더 좋은 feature 들을 뽑아내게 되서 좀더 더 잘 예측하게 되는 효과가 있다
- training 시점에 Random 한 mask 를 씌워서 여러개 모델을 만들게 되는데 test 시점에서는 drop 을 않한다
- 주의점 : test time (predict)에서는 모든 neural 이 active 하기 때문에 p 를 곱해줘서 기대값을 맞춰 준다
- Inverted Dropout 은 training 할때 먼저 p 로 나눠준다

## Adversarial
- 모델을 robust 하게 하는 방식, 즉 너무 sensitive 하지 않게 만든다
- 원래 이미지에다 0.007 노이즈를 곱하면 ....
- 사람은 거의 구분 않되지만 이 neural network 은 ....

## Transfer Training
- 데이터가 너무 적을때
- ImageNet 에 굉장히 많은 데이터로 학습시킨후, 내가 가진 적은 데이터로 마지막 Layer 만 추가시키는 방식

***
2일차 오전 강의 시작

## 질문 Deep Learning 하려면?
- 처음부러 제대로 러닝하려면 수천만개의 데이터가 있어야 한다
- 하지만 요즘은 transfer learing 으로 한다

## Deep Learing 하면, 스탠포드의 231N 강좌 들어봐야 한다

# CNN
- Convolution Neural Network
- 사실 Convolution 이 아니고 co-relation(관련성) 이다
- Fully Conneted Layer
  - filter 만들때 stretch 한다(뭉개버린다)
[CNN](https://upload.wikimedia.org/wikipedia/commons/e/e9/Max_pooling.png)
[CNN](https://upload.wikimedia.org/wikipedia/commons/d/dc/RoI_pooling_animated.gif)
- Convolution Layer
  - Width X Height X Depth (RGB 라 보통 3을 사용)

* ReLU : 불확실성을 제거해서 Decision Making 함, 작으면 0 으로하고 아니면 확 키워서 feature 를 뽑아낸다

- Zero pad 기법 : 바깥쪽에 하나씩 만들어 사이즈를 유지하는 기법
  - 원래 이미지가 noise 하게 되는 단점이 있다
- 1 X 1 Convolution : Width X Height 가 모두 1인 것, Depth 를 줄이는 목적으로 사용
  - 예) 56 X 56 X 64 인 경우 1 X 1 X 64 Filter 를 사용함
- Conv | ReLU | Pool | ~~ 반복 ~~ | Fully Connected Layer 로 구성됨
- AlexNet > ZKNet > VGG > GoogleNet
  - 2012년 > 2013년 > 2014년
- VGGNet
  - 3 X 3 Conv stride 1, pad 1
  - 3 X 3 vs 7 X 7 ?
     - 작은것을 여러개 쓰는게 낫다
- GoogleNet
  - 깊이를 늘리되 파라미터를 어떻게 줄일까?
  - Efficient 'Inception' module
  - 'Inception' module
    - Naive Inception module
      - parallel filter 를 적용
      - 문제점
        - depth 가 너무 깊어져
      - 그래서 1 X 1 Conv 를 적용해서 demension reduction 함
  - module 은 같지만 Weight 값은 모두 다르다
- ResNet
  - Residual : 남는것
  - Very deep : 152 layer
  - deep 했을때 죽을때 문제인데(미분하면 0 이 되는 것)
  - 들어온 것에서 X 를 뺀것을 학습한답

- 그외
  - Network to Network
  - Wide Residual Networks
    - 152 Layer original -> 50 Layer wide 로 달성함
  - ResNeXt
  - FractalNet : Ultra-Deep
  - DenseNet
  - SqueezeNet : 열심해 training 해서 오세요 대신 하드웨어로 작게 만들어 드릴게요하는 하드웨어에서 처리


***
2일차 오후 강의 시작
# optimization
- 최적의 Weight 를 찾는 방법
- 일반적인 경우와 머신러닝의 최적화는 약간 다르다 : cost function minimize 가 다가 아니다
- loss function 이 미분 불가능한 경우가 있을수 있으므로

## local minimization
- 주변에서 제일 작은 loss 값을 local minimun 이라고 한다
- global minimun 을 찾는다는 보장이 없다

## optimization 기법
- gradient decent 기본개념
  - x` 가 양수이면 x를 감소시키고
  - x` 가 음수이면 x를 증가시켜 기울기를 감소시킨다

## Algorithms for Optimization

## Stochastic Gradient Decent
- 일반적인 Gradient Decent 에서 임의의 몇개만 추려서 Weight 를 업데이트 한다
- 덜 정확하다는 단점이 있지만 성능이 좋아서 최종적으로 결과에 더 빨리 수렴하게 된다
- θ <- θ - εg
* ε : 엡실론 - mini batch, hyperparameter
- 타원형(Poor Conditioning)인 경우 SGD 가 늦게 수렴하는 단점이 있다(지그제그가 심하다)
- 그리고 Saddle point(미분값이 0 이므로) 에서 멈추는 단점이 있다.
* Saddle point : min 도 아니고 max 도 아닌 점

## SGD + Momentum(가속도:움직이던 속도)
- Saddle point 와 Local Minima 를 피하기 위해서 사용됨

## Nesterov Momentum
- Velocity

## AdaGrad
- Learning rate 를 미분하면서 이동하는데, 이 값이 작아지면 Learning rate 도 낮추자는 아이디어

## RMSProp
- 현재의 Weight 에 .. ?????

## Adam
- Momentum + AdaGrad 합친것
- 일반적으로 잘된다

## Learning Rate
- 너무 작다면, 시간이 지날수록 천천히 W 를 수렴하게되고
- 너무 크면, 결과가 잘못 나올수 도 있다
- 휴리스틱(자주사용되는..)
  - exponentiol decay

## Second Order Optimization
- BFGS
- LBFGS : full batch

## Data Processing
- 보통 zoro centering 을 해준다
- 평균을 구해서 평균을 0 으로 맞춰준다
- 각 x 의 표준편차를 구해서 나눠준다
- PCA : rotate 해서 좀더 Y 를 구하기 쉬운형태로 바군다

## Batch Normalization 
- hidden layer 도 Normalization 을 해주는 기법
- feature 가 여러개인데, 각각의 Layer 는 layer 를 거치면서 각각의 feature 가 나온다고도 생각할수 있다
- 일종의 regularization 이라고 해석할수도 있다
- 평균으로 빼고 표준편차로 나눠주고 이 값을 감마 + 베타를 더한 값으로 출력한다

## Supervised Pretraining
- Greedy Supervised Learning : Layer 를 하나씩 쌓아나가는 기법

## Design Models to Aid Optimization
- 최적화보다 Model 을 잘만들어야 한다
- Network Architecture 를 쓰면서 Neural Network 가 성능이 좋아진것처럼 모델을 잘 만드는게 중요하다


# Autoencoder
- input 을 output 으로 바꾸는 방식 : 원래 입력한 값과 결과값이 같아지도록
- encoder 와 decoder 로 구성되어 있음
- 입력데이터에서 중요한 feature 를 뽑기위함임
- Undercomplete Autoencoder : h 가 x 차원보다 작은것
  - x 가 20개 feature 가 있으면 이걸 10개로 hidden layer(code) 를 만들고 다시 20개의 결과를 만들어내는 방식
  * autoencoder 가 PCA 와 굉장히 유사하다
- Overcomplete(Reqularized) Autoencoder : h가 x 차원보다 큰것
  - 사실 차원 축소가 아닌데 다시 Reqularized 해서 sparse 해서 Undercomplete 효과가 나도록 하는 기법
  - Sparse Autoencoder 
  - Denoising Autoencoder : 노이즈를 제거하는 과정에서 feature 를 잘 뽑아낼수 있다는 취지
    - 자기를 만든 점을 가장가까운 점으로 이동하려는 성격을 띈다
  - Contractive Autoencoder
    - x 가 조금 바뀌어도 hidden layer 가 크게 바뀌지 않게 noise 에 덜영향을 받도록
- hidden Layer 의 Deep 하게 많이 만들면 성능이 좋아진다
  - 그런데 쉽게 만들수 없으므로 hidden layer 를 하나씩 학습하면서 늘려나가는 방식을 많이 취한다
  - 이렇게 하면 robust 하게 잘될수 있다

***
3일차 오전 강의 시작

# RNN
- Sequential data, 길이가 무한한 데이터도 처리가 가능함
- h = w * x
![RNN](http://www.wildml.com/wp-content/uploads/2015/09/rnn.jpg)
- 예를 들어 음성이 들어오면 지금까지 들은 단어가 hidden state 에 존재하는 방식
- RNN 에서 loss 는 각각 나온 loss 를 다 합해주는 식으로 loss 를 구한다
- ht : hidden state 인데 이때 

## Teacher Forcing
- hidden state 가 다시 input 으로 넘어가는게 일반적인데 output 이 hidden state 의 input 으로 입력되서 학습을 빨라지게 하는 경우도 있다
- 병렬로 처리가 가능하다는 장점이 있다

## Bidirectional RNN
- 뒤의 단어를 들어야 해당 의미를 잘번역할 수 있는 경우가 있다
- 뒷부분을 알면 정확하게 이해할수 있는 경우 사용
- 원래 RNN 은 이전 단어를 바라보게 되어 있는데, 이경우 뒤의 단어의 state 를 넘기는 경우가 bidirectional RNN 이다(reverse, backword)
- 번역, 필기인식 등

## Sequence to Sequence
- 마지막 hidden state 가 context 가 된다

## Application
### Image Captioning
- CNN 의 결과를 RNN 의 hidden Layer 입력값을 활용

## Long term dependencies
- h^t 에서 t 가 너무 커지게 되면 metrics 자체가 불안해질수 있다
- 값이 너무커지거나 작어지게 되면 문제가 된다
  - vanishing or exploding gradient problem
  - 이문제로 LSTM 이 나오게 됨

### Strategies for Long term dependencies(해결방안)
#### skip connection
- 건너뛰면 완화가 된다

#### Leaky Units
- 내가 가진 값이랑 새로 들어온 값을 조절해 주는 방식
- 즉 이전 state 를 계속 유지하거나 새로 들어온 state 의 비중을 높이거나 하는 방식이다

#### Removing Connections
- 연결을 일부러 끊고 긴것으로 대체하는 것, 즉 체이닝을 감소시킴

#### Gated RNNs
- 위의 녀셕들을 역어 놓은 것
- state 를 계속 유지할 것인지 버릴것인지를 잘 관리하자 라는 컨셉

## LSTM
- 거의 이게 default 다
- tanh 는 -1 ~ 1 사이
- sigmoid 는 0 ~ 1 사이
- i f o g
  - i : input gate
  - f : forge gate
  - o : ouput gate
  - g : gate gate

## Gradient Clipping
- gradient 가 급증하는 것을 적당히 줄도록 바꿔줌
- L2 norm 을 조정해서 gradient 를 적당하게 낮추도록 바꿔줌



***
3일차 오후 강의 시작

# Generative Models

## Probability Model
- P(x,z)
- 예) 음성인식  word sequence 로 바꾸는 것
  x 는 어쿠스틱 음성, z 는 text
- sum rule : 둘중에 하나를 나타내거나 없애거나 함
  - P(x) = 
- product
  - P(x,z) = P(x|z)P(z) = P(z|x)P(x)
  - Baye's Theory
  - P(z|x) 를 구하는게 art 다
  - approximation
    - stockastic(monte carle sampling)
    - determinstic approximation(Variation Inference) : 예를 들어 가우시안
- 이걸 왜 먼저 설명하냐? Generative Models 이 생각보다 엉성해서
- Probabiliy Approach 다
- distributed data
- sounds good : 사기로 빠지기 쉽다
- generated model 은 auto encoder 와 반대로 decoder 에 관심이 있는 것이다
- 히든레이어를 만들면 지가 알아서 y 를 만들어내지 않느냐 : 이것에 촛점이 있는 것이다
- autoencorder 는 아니다, autoencoder 의 구조만 가지고 decorder 만 사용한다.
- interactable 하다
- tractable 하니깐 maximize 할수 있다
- VA, GAN

## GAN
- game theoretic approach
- Two player
  - Generator Network
  - Discriminator Network
- random noise : 내가 먹어보지 못한것

## 실습파일
http://data.snu.ac.kr/class/cnn2.zip
http://data.snu.ac.kr/class/RNN.zip




## 모르겠는 단어
- bais : http://bywords.tistory.com/entry/번역-유치원생도-이해할-수-있는-biasvariance-tradeoff
- epoch : 데이터가 너무 큰 경우 minibatch 나누는데 하다보면 다 읽는데 그때 1 epoch 이라고 한다.
- activation function : 활성함수라고도 하며, 일반적으로 학습시키는 함수 f 를 가르킴
- covariance
- sigmoid
- ReLU : Rectified 
  - rectify : 잘못된 것을 바로 잡다
- Pool
- RNN : http://aikorea.org/blog/rnn-tutorial-1/
- covariance
- tanh : https://ko.wikipedia.org/wiki/쌍곡선함수
* http://newsight.tistory.com/68

