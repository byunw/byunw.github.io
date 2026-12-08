---
permalink: /machine-learning-fundamentals/
layout: single
author_profile: false
---

$$
\text{Accuracy}
=
\frac{\text{Number of correct predictions}}
{\text{Total number of predictions}}
$$

$$
\text{Precision}
=
\frac{\text{True Positive}}
{\text{True Positive + False Positive}}
$$


$$
\text{Recall}
= 
\frac{\text{True Positive}}
{\text{True Positive + False Negative}}
$$

$$
\text{Macro-F1}
=
\frac{1}{K}
\sum_{k=1}^{K}
\left(
2
\frac{\text{Precision}_k \cdot \text{Recall}_k}
{\text{Precision}_k + \text{Recall}_k}
\right)
$$

$$
\text{Mean}
= 
\frac{\text{sum of all numbers}}
{\text{count of all numbers}}
$$

The concept of mean is used in my ml project. 
One of components of my model is a mean pooling layer and this layer applies the concept of mean 
to every column of the output of HuBERT-ECG which is the sublayer of my model along with the MLP layer. 

The concept of mean is also used in the data preprocessing code in my ml project.



$$
\text{Variance}
=
\frac{(x_1-\mu)^2 + (x_2-\mu)^2 + \cdots + (x_n-\mu)^2}{n}
$$

$$
\sigma(x)
=
\frac{1}{1 + e^{-x}}
$$

$$
\text{Softmax}(z_i)
=
\frac{e^{z_i}}
{\sum_{j=1}^{K} e^{z_j}}
$$

$$
\text{Population}
=
\text{the entire set of data}
$$

$$
\text{Sample}
=
\text{a subset of the population}
$$

<br>
<br>

What is back-propagation?
Let's first look at the fully-connected neural network (MLP).
![Fully connected neural network](../images/fully-connected-neuralnetwork.png)

The fully-connected neural network has initial weights. When the two inputs are fed into the network, 
15 and 15 are outputted (if softmax layer is used, the outputs will be turned into a vector of probabilities [0.5,0.5]). The mean-squared loss of 25 is calculated and then backpropagation occurs (gradients of weights are computed). 
Then, gradient descent can be applied to all the weights of the fully-connected neural network. What is gradient descent trying to achieve?


What is **dropout?**

HuBERT-ECG has a dropout layer (dropout (p=0.1)). This layer does the change the input matrix dimension but converts each element of the input matrix
to 0 with probability 0.1 and if the mask becomes 1, the element apprxoimately becomes the original element multiplied by 1.111. 

What is **CrossEntropyLoss?**

CrossEntropyLoss is defined as the following.

$$
\begin{aligned}
\text{CrossEntropyLoss} &= -\sum_{c=1}^{C} y_c \log(p_c) \\
\text{where}\quad C &= \text{number of classes} \\
y_c &= \text{one-hot label for class (either 0 or 1)} c \\
p_c &= \text{probability of class } c
\end{aligned}
$$

Now we have defined CrossEntropyLoss, let's calculate CrossEntropy for different cases.

Example 1:
y_c = [0 0 1],
p_c = [0.01 0.01 0.98]

For example 1,

$$
\text{CrossEntropyLoss}
= -\left(0\ln(0.01) + 0\ln(0.01) + 1\ln(0.98)\right)
= -\ln(0.98)
\approx 0.02
$$


Example 2:
y_c = [0 0 1],
p_c = [0.98 0.01 0.01]


For example 2,

$$
\text{CrossEntropyLoss}
= -\left(0\ln(0.98) + 0\ln(0.01) + 1\ln(0.01)\right)
= -\ln(0.01)
\approx 4.60
$$

When a high probability is assigned to the wrong class, the CrossEntropyLoss is higher.

Example 3:
y_c = [0 0 1],
p_c = [0.33 0.35 0.32]


For example 3,

$$
\text{CrossEntropyLoss}
= -\left(0\ln(0.33) + 0\ln(0.35) + 1\ln(0.32)\right)
\approx 2.18
$$

When a lower probability is assigned to the wrong class compared to example 2,
the CrossEntropyLoss is lower. 

Example 4:
y_c = [0 0 0 1] ,
p_c = [0 0 0 1]


$$
\text{CrossEntropyLoss}
= -\left(0\ln(0) + 0\ln(0) + 0\ln(0) + 1\ln(1) \right) = 0
$$

When a high probability is given to the correct class, CrossEntropyLoss is tiny.  




What is **regularization?**

Regularization is any supplementary technique that makes the model generalize better, i.e. produce
better results on the test dataset. There are different types of regularization. The internal of a model can be a regularizer. 
Regularization can also be achieved by adding a regularizer R into the loss function. Choosing the right optimizer and correctly choosing the right 
hyperparameters (the learning rate) are a form of regularization. 

**Convolution Operation**

Hubert-ecg has a convolution layer. Now, lets do a simple convolution operation to practice.
Let's assume the following: 
Input: [1,2,3,4], filter = [2,3], stride=1.

Convolution output: [8,13,18]. In this case, the input was downsized.

이 아래부터는 이제 한국에 와 있기 때문에 한국어로 작성하려고 한다.

**Attention mechanism은 무엇인가?**

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

그럼 Attention mechanism에서 Q,K,V가 의미하는것은 무엇일까? 

이 수식은 자체는 따라가기 별로 어렵지 않은 수식이다. 하지만 이 수식에서 Q,K,V가 무엇을 의미하는지는 이해하기 쉽지 않다.
이 수식에 대해서 최근에 질문을 받았는데 제대로 답하지 못하였다. 그래서 이 수식에서 Q,K,V가 무엇을 뜻하는지 깊이 이해해보려고 한다.

**AdamW update equation은 무엇인가?**

내가 진행해오던 프로젝트에서 다음 코드를 별 생각없이 사용하고 있었는데 AdamW update equation을 알아보자!

코드: optimizer = AdamW(model.parameters(),lr=3e-5)

  
$$
\theta_t = \theta_{t-1} - \eta \frac{\hat{m}_t}{\sqrt{\hat{v}_t}+\epsilon} - \eta\lambda\theta_{t-1}
$$

AdamW update equation은 엄청 복잡하지는 않다. 그럼 이제 AdamW update equation의 내부 요소의 의미를 차근 차근 알아보자!

$$
\theta_t = \text{새로운 parameter 값}
$$

$$
\theta_{t-1} = \text{이전 parameter 값}
$$

$$
\eta = \text{Learning Rate}
\quad \text{(내 프로젝트에서는 이 값으로 0.00003을 사용하였다)}
$$

$$
\lambda = \text{Weight Decay Coefficient}
\quad \text{(내 프로젝트에서는 이 값으로 0.01을 사용하였다)}
$$

$$
\epsilon = \text{작은 상수이다}
\quad \text{(내 프로젝트에서는 0.00000001을 사용하였다)}
$$

$$
\hat{m}_t = \frac{m_t}{1-\beta_1^t}
$$

$$
\hat{v}_t = \frac{v_t}{1-\beta_2^t}
$$

$$
m_t = \beta_1 m_{t-1} + (1-\beta_1)g_t
$$

$$
v_t = \beta_2 v_{t-1} + (1-\beta_2)g_t^2
$$

이제 AdamW update equation에서 모든 요소를 살펴보았다. 

이제 실제로 내 프로젝트에 있는 optimizer.step()이 AdamW update equation을 따르는지 몸소 검증해보자!

optimizer.step()은 AdamW equation에 따라서 model parameter를 업데이트 시킨다ㅎㅎ
주의할 점: 프로젝트의 원래 코드는 다음과 같았는데: optimizer = AdamW(model.parameters(),lr=3e-5), 
         optimizer.step()이 AdamW equation에 따라서 model parameter를 업데이트 하는지 판단하기 위해서는 다음 코드를 사용하였다: optimizer = AdamW(model.parameter(),lr=0.01).



**LayerNorm은 무엇인가?**
  HuBERT-ECG는 LayerNorm을 가지고 있다.
  그러면 이 레이어는 무엇을 하는거인가?
  이 레이어는 input matrix의 모든 값을 해당 값의 row의 평균값을 뺴고 해당 값의 row의 standard deviation으로 나누고
  해당 값의 column의 gamma 값으로 곱하고 해당 값의 column의 beta값을 더한다.
  HuBERT-ECG의 어떤 LayerNorm 레이어는 512개의 gamma 값과 512개의 beta 값을 가지고 있다.
  
   










  
  













