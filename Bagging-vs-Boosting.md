# 集成学习方法
## 0，集成学习
> 1. 集成学习(ensemble learning)通过构建并组合多个学习器来完成学习任务。集成学习通过将多个学习器进行结合，常获得比单一学习器显著优越的泛化性能。
> 1. 原则是要获得比单一学习器更好的性能，个体学习器应该好而不同。即个体学习器应该具有一定的准确性，不能差于弱学习器，并且具有多样性，即学习器之间有差异。
> 1. 根据个体学习器的生成方式，目前集成学习分为两大类：
   >  * 个体学习器之间不存在强依赖关系，可同时生成的并行化方法。代表是Bagging和随机森林
   >  * 个体学习器之间存在强依赖关系，必须串行生成的序列化方法，代表是Boosting
## 1,Bagging
![Bagging图示](https://mmbiz.qpic.cn/mmbiz_jpg/0vU1ia3htaaNZQzoIUFOxc1OlswJs9dPL1tCfBLktN4z0SF6b3pATOxKicxJMQKNKIldFic9ib3UH0KRycZCEgr6Mw/?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
> * 要想让算法性能得到提升，个体学习器间应该具有独立性。
> * Bagging给出的做法是对训练集进行采样，采样方法是有放回的采样。初始训练集中大概有63.2%的数据出现在采样集中。
> * 产生不同的训练子集后，再从每个训练子集中训练一个基学习器。**由于训练数据不同，我们的基学习器可望有很大的差异**
> * Bagging在预测输出时，对于分类问题，采用简单投票法；对于回归问题，采用简单平均法。

**Bagging优点**
> 1. 高效。Bagging集成与直接训练基学习器的复杂度同阶
> 1. Bagging能不经修改的适用于多分类和回归任务。
> 1. 包外估计。使用剩下的样本作为验证集进行包外估计

***

> * **Bagging主要关注降低方差(low variance)**
> * **而Boosting主要关注于降低偏差(low bias)**
> * **对于这个的理解可以参考[这里](http://blog.csdn.net/shenxiaoming77/article/details/53894973)**

***
