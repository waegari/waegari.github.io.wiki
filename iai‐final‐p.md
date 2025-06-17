**Q1.** In a Bayesian Network, conditioning on a non-collider node can open a previously blocked path.  
**A1.** False  
**해설:** Non-collider(체인/포크 구조)에서는 조건을 주면 경로가 막힌다.

**Q2.** The Markov property states that the future is independent of the past given the present.  
**A2.** True  
**해설:** 마르코프 성질은 현재 상태만이 미래에 영향을 미침을 의미한다.

**Q3.** A Deep Neural Network with ReLU activation cannot represent non-linear functions.  
**A3.** False  
**해설:** ReLU도 충분히 복잡한 비선형 함수 근사를 할 수 있다.

**Q4.** In a Decision Tree, information gain is maximized when all samples at a node belong to the same class.  
**A4.** True  
**해설:** 순수 노드(엔트로피 0)에서는 정보 이득이 최대다.

**Q5.** Conditional independence always implies d-separation in a Bayesian Network.  
**A5.** False  
**해설:** 그래프 구조상 d-separation이 조건부 독립성을 예측하지만, 그 역은 일반적으로 성립하지 않는다.

**Q6.** Batch Normalization can accelerate the training of deep neural networks by reducing internal covariate shift.  
**A6.** True  
**해설:** 배치 정규화는 분포 변화를 줄여 학습을 빠르게 만든다.

**Q7.** All Convolutional Neural Networks must use padding to function correctly.  
**A7.** False  
**해설:** Padding 없이도 작동할 수 있으나, 정보 손실이 발생할 수 있다.

**Q8.** In an RNN, exploding gradients can be mitigated by gradient clipping.  
**A8.** True  
**해설:** gradient clipping은 기울기 폭주 문제 해결에 효과적이다.

**Q9.** The softmax function outputs a probability distribution over classes.  
**A9.** True  
**해설:** 소프트맥스는 각 클래스의 확률값으로 해석된다.

**Q10.** A fully connected layer with 10,000 input and 1,000 output units has exactly 10,000 parameters.  
**A10.** False  
**해설:** FC 레이어의 파라미터 수는 10,000*1,000개에 bias 포함.

**Q11.** In the context of Transformers, positional encoding is necessary because self-attention alone cannot encode order information.  
**A11.** True  
**해설:** 순서 정보는 position encoding으로 추가된다.

**Q12.** The output size of a convolutional layer only depends on the filter size and stride, not on the padding.  
**A12.** False  
**해설:** 패딩도 출력 크기에 직접적으로 영향을 준다.

**Q13.** LSTM networks can remember information for longer periods than vanilla RNNs.  
**A13.** True  
**해설:** LSTM은 게이트 구조로 긴 시퀀스 정보를 보존한다.

**Q14.** The entropy of a perfectly predictable random variable is zero.  
**A14.** True  
**해설:** 예측 가능성 100%이면 엔트로피(불확실성)는 0이다.

**Q15.** Dropout is a regularization technique that randomly removes neurons during training.  
**A15.** True  
**해설:** Dropout은 신경망 일부를 임의로 비활성화하여 과적합을 줄인다.

**Q16.** The learning rate in gradient descent determines how quickly the model will converge to a minimum.  
**A16.** True  
**해설:** 학습률이 너무 크거나 작으면 최적화가 어려워진다.

**Q17.** The Gini index is only used in regression trees.  
**A17.** False  
**해설:** Gini index는 분류 트리에서 주로 사용된다.

**Q18.** Residual connections in ResNet help prevent the vanishing gradient problem.  
**A18.** True  
**해설:** Residual connection은 gradient가 깊은 층까지 잘 전달되도록 돕는다.

**Q19.** In reinforcement learning, the Q-value represents the expected reward for an action.  
**A19.** True  
**해설:** Q-value는 특정 상태에서 행동을 선택했을 때의 기대 보상이다.

**Q20.** In a probabilistic graphical model, an edge always implies a direct causal relationship.  
**A20.** False  
**해설:** 그래프의 edge는 상관관계, 인과관계, 조건부 의존 중 하나를 의미할 수 있다.

**Q21.** Given a Bayesian Network with P(A) = 0.3, P(B|A) = 0.6, P(B|¬A) = 0.2, compute P(B).
**A21.** P(B) = 0.3*0.6 + 0.7*0.2 = 0.18 + 0.14 = 0.32  
**해설:** 전체 확률 공식 적용.

**Q22.** For the above, compute P(A|B).
**A22.** P(A|B) = (P(B|A)P(A))/P(B) = (0.6*0.3)/0.32 ≈ 0.5625  
**해설:** 베이즈 정리 적용.

**Q23.** In a CNN with input size 32x32x3, filter size 3x3, stride 1, padding 1, 16 filters, what is the output size?
**A23.** (32-3+2*1)/1+1 = 32 → 32x32x16  
**해설:** 패딩을 포함한 출력 크기 공식 적용.

**Q24.** How many parameters does the above CNN layer have?
**A24.** (3x3x3+1)*16 = 28*16 = 448  
**해설:** 각 필터 당 weight + bias, 필터 수 곱.

**Q25.** For a fully connected layer with input size 784 and output size 100, calculate the number of weights and biases.
**A25.** weights: 784*100 = 78400, bias: 100  
**해설:** weight는 입력*출력, bias는 출력 노드 수.

**Q26.** If a batch of 32 images passes through the CNN in Q23, what is the shape of the output?
**A26.** 32x32x32x16  
**해설:** 배치 크기를 맨 앞에 추가.

**Q27.** Given an RNN: h_t = tanh(Whx_t + Uh_{t-1} + b), if Wh is 5x10 and Uh is 5x5, how many parameters in total (excluding bias)?
**A27.** 5x10 + 5x5 = 50 + 25 = 75  
**해설:** weight 행렬 합산.

**Q28.** For a Decision Tree, given class probabilities [0.8, 0.2], what is the entropy at this node?
**A28.** -0.8log2(0.8)-0.2log2(0.2) ≈ 0.7219  
**해설:** 엔트로피 공식.

**Q29.** If a convolutional layer has 32 filters of size 5x5x16, what is the total number of trainable parameters (including bias)?
**A29.** (5x5x16+1)*32 = 401*32 = 12832  
**해설:** 필터 당 파라미터에 필터 개수 곱.

**Q30.** In a softmax layer with 3 classes, what is the output vector for input z = [2,1,0]?
**A30.** [e^2/(e^2+e^1+e^0), e^1/(e^2+e^1+e^0), e^0/(e^2+e^1+e^0)]  
**해설:** 소프트맥스 계산 공식.

**Q31.** Compute the output of a 1D convolution with kernel [1, 0, -1] over input [2, 3, 0, 1] with stride 1 and no padding.
**A31.** 첫번째 윈도: 2*1+3*0+0*(-1)=2, 두번째: 3*1+0*0+1*(-1)=2  
**해설:** 컨볼루션 윈도우별 곱셈/덧셈.

**Q32.** In Q31, what is the length of the output?
**A32.** 입력 길이 - 커널 길이 + 1 = 4-3+1=2  
**해설:** 1D 컨볼루션 출력 길이 공식.

**Q33.** Given a sigmoid neuron with input z=2, compute the output.
**A33.** σ(2) = 1/(1+e^{-2}) ≈ 0.8808  
**해설:** 시그모이드 함수 공식.

**Q34.** Given Q33, what is the derivative of the output w.r.t z?
**A34.** σ(2)*(1-σ(2)) ≈ 0.8808*0.1192 ≈ 0.1057  
**해설:** 시그모이드 미분 공식.

**Q35.** In an LSTM cell, if input, forget, and output gates are all 1, and cell input is 2, what is the output?
**A35.** output = tanh(2) ≈ 0.964  
**해설:** 모든 게이트가 1이므로 셀 상태가 그대로 출력됨.

**Q36.** For a transformer encoder with 4 heads, model dim 64, key/query/value dim 16, how many parameters per head (excluding bias)?
**A36.** 64*16*3 = 3072  
**해설:** Q, K, V 각각에 대한 가중치.

**Q37.** Given categorical probabilities [0.5, 0.25, 0.25], what is the cross-entropy loss if true label is class 1?
**A37.** -log(0.5) ≈ 0.6931  
**해설:** 정답 클래스 확률에 log 취함.

**Q38.** In a two-layer network with input 4, hidden 3, output 2, what is the total number of trainable weights (excluding bias)?
**A38.** 4*3 + 3*2 = 12+6=18  
**해설:** 층별 입력*출력 합산.

**Q39.** If you apply ReLU to [-1, 2, 0, -3], what is the result?
**A39.** [0, 2, 0, 0]  
**해설:** 0이하 값은 0, 나머지는 그대로.

**Q40.** (꼬리) If Q39’s input is multiplied by 2 before ReLU, what is the output?
**A40.** [-2, 4, 0, -6] → [0, 4, 0, 0]  
**해설:** 입력값 2배 후 ReLU 적용.

**Q41.** Explain d-separation in the context of Bayesian Networks.  
**A41.** D-separation은 조건부 독립성을 판단하기 위한 그래프 구조적 기준이다. 경로가 막히는지(차단되는지) 여부로 변수들의 조건부 독립성을 추론한다.

**Q42.** What is the purpose of an activation function in a neural network?  
**A42.** 신경망에서 activation function은 비선형성을 부여하여 복잡한 함수를 근사하게 만든다.

**Q43.** Compare LSTM and GRU.  
**A43.** 두 구조 모두 장기 의존성 문제를 해결하지만, GRU는 구조가 더 간단해 계산량이 적고, LSTM은 더 많은 게이트로 복잡한 시퀀스 정보를 더 잘 처리할 수 있다.

**Q44.** Describe the vanishing gradient problem.  
**A44.** 역전파 시 미분값이 반복 곱해져 0에 수렴하여 학습이 어려워지는 현상이다.

**Q45.** State two advantages of self-attention over RNNs.  
**A45.** 병렬 연산 가능, 장기 의존성 처리 우수.

**Q46.** How does dropout prevent overfitting?  
**A46.** 학습 시 일부 뉴런을 임의로 꺼서 네트워크가 특정 노드에 과적합하지 않도록 한다.

**Q47.** What is information gain and how is it used in decision trees?  
**A47.** 정보 이득은 엔트로피 감소량으로, 가장 높은 정보 이득을 주는 속성 기준으로 분할한다.

**Q48.** Explain batch normalization.  
**A48.** 미니배치 단위로 평균과 분산을 정규화하여 내부 공변량 이동을 줄이고 학습을 빠르게 만든다.

**Q49.** Define Markov Decision Process (MDP).  
**A49.** 상태, 행동, 보상, 전이 확률로 구성된 강화학습의 수학적 모델이다.

**Q50.** Why is positional encoding needed in transformers?  
**A50.** 순서 정보가 attention 구조에 직접 포함되지 않아 positional encoding으로 보완한다.

**Q51.** What does cross-entropy loss measure?  
**A51.** 모델의 예측 분포와 실제 정답 분포의 차이를 측정한다.

**Q52.** Describe gradient clipping.  
**A52.** 기울기가 폭주할 때 일정 임계값 이상은 잘라내어 안정적 학습을 유도한다.

**Q53.** How does early stopping work in model training?  
**A53.** 검증 오차가 더 이상 줄지 않으면 학습을 조기 종료하여 과적합을 방지한다.

**Q54.** What is the receptive field in a CNN?  
**A54.** 한 뉴런의 출력이 입력 데이터의 어느 범위에 영향을 받는지를 의미한다.

**Q55.** How does backpropagation update the weights?  
**A55.** 손실 함수의 미분값(gradient)을 이용하여 가중치를 반대 방향으로 업데이트한다.

**Q56.** What is a residual connection and why is it important?  
**A56.** 입력을 출력에 더하는 skip connection으로, gradient 소실 문제를 완화한다.

**Q57.** Explain the difference between overfitting and underfitting.  
**A57.** overfitting은 학습 데이터에 과하게 적합, underfitting은 너무 단순하여 학습/테스트 모두 성능이 낮다.

**Q58.** Why do we use non-linear activation functions in deep learning?  
**A58.** 비선형 활성화 함수 없이는 신경망이 선형 변환만 할 수 있어 복잡한 패턴을 학습할 수 없다.

**Q59.** What is the difference between generative and discriminative models?  
**A59.** 생성 모델은 데이터 분포 자체를 학습, 판별 모델은 경계 또는 확률만 학습한다.

**Q60.** Describe the role of the query, key, and value in self-attention.  
**A60.** 쿼리는 현재 단어, 키와 값은 모든 단어에 대해 가중치 산출 및 정보 결합에 쓰인다.


# Advanced Final Exam Prediction Set

## True/False Questions (20)

**Q1.** In a Bayesian Network, conditioning on a descendant of a collider can open a path that was previously blocked.
**A1.** True
**해설:** Collider(브이-스트럭처)의 후손 노드를 conditioning(관찰)하면 정보의 흐름이 열린다.

**Q2.** If two nodes are d-separated in a Bayesian Network, they are always independent regardless of the probability distribution.
**A2.** False
**해설:** d-separation은 조건부 독립성을 예측하지만, 실제 분포가 구조와 불일치할 경우 항상 독립이 아닐 수도 있다.

**Q3.** For any function, the ReLU activation guarantees a unique global minimum in the loss landscape of a neural network.
**A3.** False
**해설:** ReLU는 비선형성은 제공하지만, 최적화의 global minimum을 보장하지 않는다.

**Q4.** The Kullback-Leibler divergence is symmetric with respect to its two input distributions.
**A4.** False
**해설:** KL divergence는 비대칭이다: KL(P‖Q) ≠ KL(Q‖P)

**Q5.** In multi-head self-attention, each head learns different representations even if initialized identically.
**A5.** True
**해설:** 학습 과정에서 각 head가 다른 부분에 주목하도록 유도되며, 학습 데이터와 역전파 영향으로 달라진다.

**Q6.** The universal approximation theorem states that a feedforward neural network with a single hidden layer can approximate any function given enough neurons and the right activation function.
**A6.** True
**해설:** 단일 은닉층만으로 임의의 연속함수를 근사할 수 있음을 보장한다.

**Q7.** L1 regularization can force weights to become exactly zero, promoting sparsity in a neural network.
**A7.** True
**해설:** L1 정규화는 계수 일부를 0으로 만들며 희소성(sparsity)을 유도한다.

**Q8.** In stochastic gradient descent, the variance of the gradient estimate increases as the batch size decreases.
**A8.** True
**해설:** 배치가 작을수록 추정 기울기의 분산이 커진다.

**Q9.** The receptive field of a neuron in a deep CNN always increases monotonically with the depth of the network.
**A9.** False
**해설:** 구조에 따라 pooling, stride, skip connection 등으로 receptive field가 변칙적으로 바뀔 수 있다.

**Q10.** The expressivity of a neural network increases exponentially with the number of layers, all else equal.
**A10.** True
**해설:** 층이 깊어질수록 표현력은 비선형적으로 증가할 수 있다.

**Q11.** For any Markov Decision Process, there exists a deterministic optimal policy.
**A11.** False
**해설:** 최적 정책은 반드시 확률적일 수도 있다 (특정 상태에서 동치값의 선택).

**Q12.** The Adam optimizer always converges faster than vanilla SGD for all types of neural network architectures.
**A12.** False
**해설:** Adam이 항상 더 빠르진 않으며, 특정 데이터셋/아키텍처에서 SGD가 더 잘 동작할 수 있다.

**Q13.** The eigenvalues of the Hessian matrix determine the curvature of the loss surface in neural network optimization.
**A13.** True
**해설:** Hessian의 고윳값은 로스 함수의 곡률 정보를 담고 있다.

**Q14.** In an autoencoder, using too small a latent space may lead to loss of important information.
**A14.** True
**해설:** 잠재 공간의 차원이 너무 낮으면 정보 손실로 인해 복원이 어렵다.

**Q15.** In a Transformer model, masked self-attention is used in the encoder.
**A15.** False
**해설:** Masked self-attention은 디코더에서 사용되며, 인코더는 전체 시퀀스에 접근 가능하다.

**Q16.** The learning rate schedule can help escape local minima by temporarily increasing the step size.
**A16.** True
**해설:** 러닝레이트 스케줄링은 local minima 탈출을 돕기도 한다.

**Q17.** If a function is convex, then any local minimum is also a global minimum.
**A17.** True
**해설:** 볼록 함수(convex function)에서 모든 지역 최소점은 전역 최소점이다.

**Q18.** In reinforcement learning, value iteration always converges in a finite number of steps for finite MDPs.
**A18.** True
**해설:** 상태 공간이 유한하다면 value iteration은 유한 단계 내에 수렴한다.

**Q19.** Weight tying in neural language models means sharing the same weights between the input and output embedding layers.
**A19.** True
**해설:** 입력/출력 임베딩 가중치를 동일하게 공유하는 방법이다.

**Q20.** Variational autoencoders (VAEs) maximize the marginal likelihood directly by integrating over the latent variable.
**A20.** False
**해설:** VAE는 변분 하한(ELBO)를 최대화하며, 직접적으로 적분하지 않고 근사한다.

---

## Calculation Problems (20, with sub-questions)

**Q21.** Given a Bayesian Network where $P(A) = 0.4$, $P(B|A) = 0.7$, $P(B|\neg A) = 0.1$, and $P(C|B) = 0.5$, $P(C|\neg B) = 0.2$,
compute $P(C)$.

**A21.** $P(C) = P(B)P(C|B) + P(\neg B)P(C|\neg B)$
$P(B) = 0.4 \times 0.7 + 0.6 \times 0.1 = 0.28 + 0.06 = 0.34$
$P(\neg B) = 1-0.34 = 0.66$
따라서 $P(C) = 0.34 \times 0.5 + 0.66 \times 0.2 = 0.17 + 0.132 = 0.302$
**해설:** 전체 확률의 법칙을 단계별로 적용.

**Q22.** (Sub) Given the above, what is $P(A|C)$? (Bayes theorem)

**A22.** $P(A|C) = \frac{P(C|A)P(A)}{P(C)}$
$P(C|A) = P(B|A)P(C|B) + P(\neg B|A)P(C|\neg B) = 0.7 \times 0.5 + 0.3 \times 0.2 = 0.35 + 0.06 = 0.41$
$P(A|C) = \frac{0.41 \times 0.4}{0.302} \approx 0.543$
**해설:** 베이즈 정리를 두 단계로 활용.

---

**Q23.** In a CNN, input size is 64x64x3, filter size 7x7, stride 2, padding 3, number of filters 32. What is the output feature map size?

**A23.** Output: $\left(\frac{64-7+2 \times 3}{2} + 1\right) = \frac{63}{2}+1 = 31.5+1=32.5$
floor 적용시 $32 \times 32 \times 32$
**해설:** padding, stride 포함 공식에 주의.

**Q24.** (Sub) Calculate the number of trainable parameters for the convolutional layer above (include bias).

**A24.** $(7 \times 7 \times 3 + 1) \times 32 = (147 + 1) \times 32 = 148 \times 32 = 4736$
**해설:** 각 필터의 파라미터 수에 필터 수 곱.

---

**Q25.** For an LSTM cell with input size 20, hidden size 10, how many trainable parameters are there for all gates (input, forget, output, cell)? (no bias)

**A25.** 각 gate마다 input, hidden 모두 연결: $(20+10) \times 10 = 30 \times 10 = 300$
4개 게이트: $300 \times 4 = 1200$
**해설:** LSTM은 4개의 게이트 각각에 대해 weight 필요.

**Q26.** (Sub) Add bias parameters as well.

**A26.** Bias per gate: 10, 4개 → $10 \times 4 = 40$
Total: $1200 + 40 = 1240$
**해설:** 각 게이트별 bias 포함.

---

**Q27.** Given an MLP: input 128, hidden 64, output 10. How many trainable parameters in total (include bias)?

**A27.** (128+1)$\times$64 + (64+1)$\times$10 = 129$\times$64 + 65$\times$10 = 8256 + 650 = 8906
**해설:** FC 구조 bias는 항상 output 수만큼 추가.

**Q28.** (Sub) If a dropout rate of 0.5 is applied to the hidden layer, how many expected active hidden units per batch?

**A28.** $64 \times 0.5 = 32$
**해설:** 드롭아웃은 주어진 확률만큼만 활성화.

---

**Q29.** For an RNN cell with input size 15, hidden size 7, how many weights are needed for one time step (no bias)?

**A29.** input to hidden: $15 \times 7 = 105$, hidden to hidden: $7 \times 7 = 49$, 총합: 154
**해설:** RNN의 구조를 행렬 연산으로 해석.

**Q30.** (Sub) If you unroll the RNN for 10 time steps, how many distinct weight matrices are learned?

**A30.** 2 (input-hidden, hidden-hidden)
**해설:** RNN은 매 타임스텝마다 동일한 가중치(공유)를 사용.

---

**Q31.** Given a 1D convolution: input length 20, kernel size 5, stride 2, padding 1, what is the output length?

**A31.** $\left\lfloor \frac{20-5+2 \times 1}{2} + 1 \right\rfloor = \left\lfloor \frac{17}{2} + 1 \right\rfloor = \left\lfloor 8.5 + 1 \right\rfloor = 9$
**해설:** 1D 컨볼루션 공식 적용.

**Q32.** (Sub) For batch size 8 and 12 output channels, what is the final output shape?

**A32.** $8 \times 9 \times 12$
**해설:** 배치 크기와 출력 채널 반영.

---

**Q33.** In a transformer encoder with 8 heads, model dim 512, key/query/value dim 64, how many parameters for the projection matrices per head (no bias)?

**A33.** $512 \times 64 \times 3 = 98,304$ per head
**해설:** Q, K, V projection 각 1개, 곱셈.

**Q34.** (Sub) Total for all heads?

**A34.** $98,304 \times 8 = 786,432$
**해설:** head 수 곱.

---

**Q35.** Given softmax input z=\[3,1,0], what is the probability for the first class?

**A35.** $e^3 / (e^3 + e^1 + e^0) = 20.0855/(20.0855+2.718+1) ≈ 0.869$
**해설:** softmax 수식 적용.

**Q36.** (Sub) What is the cross-entropy loss if the true label is class 2?

**A36.** $-\log(p_2)$, $p_2 = e^1/(e^3+e^1+e^0) ≈ 2.718/23.8035 ≈ 0.114$, loss ≈ 2.17
**해설:** cross-entropy는 정답 클래스 확률의 음의 로그값.

---

**Q37.** If the entropy of a variable X is 2 bits, what is the minimum number of yes/no questions required to determine X’s value?

**A37.** 2
**해설:** 엔트로피(정보량)는 평균적으로 필요한 이진질문 횟수.

**Q38.** (Sub) If another variable Y is perfectly correlated with X, what is $H(X|Y)$?

**A38.** 0
**해설:** 완전 상관관계면 조건부 엔트로피 0.

---

**Q39.** In a Q-learning algorithm, if Q(s,a) = 5, reward = 2, $\gamma = 0.9$, and max Q(s',a')=7, what is the target value?

**A39.** Target = 2 + 0.9 $\times$ 7 = 2 + 6.3 = 8.3
**해설:** Q-learning 업데이트 공식.

**Q40.** (Sub) What is the TD error if current Q(s,a) = 5?

**A40.** TD error = 8.3 - 5 = 3.3
**해설:** TD 오차는 target - current Q.

---

## Short Answer Questions (20)

**Q41.** Describe how the backpropagation algorithm uses the chain rule to update weights in a multilayer perceptron.
**A41.** 역전파는 손실 함수의 미분을 각 층별로 체인 룰을 통해 연결하여, 각 파라미터(가중치)의 변화가 출력에 미치는 영향을 계산한 후, 그에 따라 가중치를 업데이트한다.

**Q42.** Explain the vanishing gradient problem in deep recurrent neural networks and propose a solution.
**A42.** 깊은 RNN에서 미분값이 연속 곱셈으로 0에 수렴해 학습이 거의 일어나지 않는 문제가 발생한다. LSTM, GRU 등 gate 구조를 도입하면 기울기 손실을 줄일 수 있다.

**Q43.** Compare the expressivity and trainability of deep versus shallow neural networks.
**A43.** 딥 신경망은 복잡한 함수를 더 잘 근사할 수 있지만, 기울기 소실/폭주, 최적화 난이도 등의 문제로 훈련이 더 어렵다. Shallow network는 표현력이 낮지만 학습은 쉽다.

**Q44.** What is the information bottleneck principle and how does it relate to deep learning generalization?
**A44.** 정보 병목 원리는 입력 정보 중 출력 예측에 필요한 부분만 압축해 남기려는 경향으로, 신경망의 일반화와 잡음 제거를 설명한다.

**Q45.** How does multi-head self-attention benefit sequence modeling compared to single-head attention?
**A45.** 여러 head가 각기 다른 정보(관점, 위치 등)에 집중함으로써, 다양한 특성을 동시에 추출할 수 있어 시퀀스 표현력이 높아진다.

**Q46.** Why does residual learning facilitate the training of very deep networks?
**A46.** 잔차 연결은 gradient가 사라지지 않고 바로 다음 층에 전달될 수 있도록 도와, 깊은 네트워크도 안정적으로 학습 가능하게 한다.

**Q47.** Explain the role of the KL divergence in variational autoencoders (VAE).
**A47.** VAE에서는 KL divergence를 통해 인코더의 잠재 변수 분포가 정규분포 등 prior와 가깝게 되도록 유도한다.

**Q48.** What is layer normalization and why is it often preferred in transformers over batch normalization?
**A48.** Layer normalization은 각 샘플 내 뉴런 값의 평균과 분산을 정규화하여, 배치 사이즈에 의존하지 않고 시퀀스 모델(트랜스포머 등)에서 효과적이다.

**Q49.** Discuss the trade-offs between early stopping and L2 regularization.
**A49.** Early stopping은 검증오차 기준으로 과적합을 방지하고, L2는 가중치의 크기를 직접 제한해 정규화한다. 두 방법은 상호보완적으로 사용될 수 있다.

**Q50.** What is attention masking and how is it used in language models?
**A50.** Attention masking은 특정 위치(패딩, 미래 토큰 등)를 연산에서 제외하도록 마스킹해, 모델이 잘못된 정보(예: 미래 시점)를 참조하지 못하게 한다.

**Q51.** Define the concept of “policy” in reinforcement learning and distinguish between deterministic and stochastic policies.
**A51.** 정책은 상태에서 행동을 선택하는 함수로, 결정론적 정책은 항상 동일한 행동을, 확률적 정책은 확률 분포에 따라 행동을 결정한다.

**Q52.** Explain the concept and significance of the “critical period” in neural network training.
**A52.** 초기 학습 단계에서 학습률, 데이터 등 조건에 따라 네트워크가 크게 영향을 받는 시기가 critical period로, 이후에는 학습 동역학이 고착될 수 있다.

**Q53.** What is the lottery ticket hypothesis and its implication for network pruning?
**A53.** 잘 훈련된 네트워크 안에는 초기화만 잘 된 “복권” 서브네트워크가 존재하며, 이를 찾으면 전체 성능을 거의 유지한 채로 가지치기가 가능하다는 가설이다.

**Q54.** Discuss why overparameterized neural networks can still generalize well in practice.
**A54.** 과대적합 우려와 달리, 실제로는 오버파라미터 네트워크도 적절한 정규화와 학습 전략을 쓰면 데이터의 패턴을 더 잘 포착하여 일반화할 수 있다.

**Q55.** Describe the main idea behind curriculum learning and its effect on training deep networks.
**A55.** 쉬운 예제부터 점차 어려운 예제로 학습하면, 최적화와 일반화가 쉬워진다는 원리이다.

**Q56.** What is the main difference between layer-wise pretraining and end-to-end training in deep networks?
**A56.** layer-wise는 각 층을 순차적으로 사전 학습하고, end-to-end는 전체 네트워크를 한 번에 학습한다. layer-wise는 초기화에 유리, end-to-end는 전체 조정이 가능하다.

**Q57.** How does adversarial training improve the robustness of neural networks?
**A57.** 일부러 입력에 작은 노이즈(적대적 예제)를 더해 학습하면, 모델이 노이즈에 덜 민감해지고, 안전성이 증가한다.

**Q58.** What is the role of the “temperature” parameter in the softmax function?
**A58.** 온도(temperature)를 높이면 분포가 평탄해지고, 낮추면 확률 분포가 날카로워져 샘플링/탐색 등에 활용된다.

**Q59.** Why are skip connections helpful in U-Net or ResNet architectures for segmentation or image generation?
**A59.** 하위 레벨의 정보를 상위로 직접 전달해, 정보 손실과 gradient 소실 문제를 동시에 완화한다.

**Q60.** Explain the intuition behind “No Free Lunch” theorem in machine learning.
**A60.** 모든 문제에 만능인 학습 알고리즘은 존재하지 않으며, 특정 문제에 맞는 방법이 별도로 필요하다는 원리다.