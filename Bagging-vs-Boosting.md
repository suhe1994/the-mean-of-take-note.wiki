# 集成学习方法
## 0，集成学习
> 1. 集成学习(ensemble learning)通过构建并组合多个学习器来完成学习任务。集成学习通过将多个学习器进行结合，常获得比单一学习器显著优越的泛化性能。
> 1. 原则是要获得比单一学习器更好的性能，个体学习器应该好而不同。即个体学习器应该具有一定的准确性，不能差于弱学习器，并且具有多样性，即学习器之间有差异。
> 1. 根据个体学习器的生成方式，目前集成学习分为两大类：
   >  * 个体学习器之间不存在强依赖关系，可同时生成的并行化方法。代表是Bagging和随机森林
   >  * 个体学习器之间存在强依赖关系，必须串行生成的序列化方法，代表是Boosting
## 1,Bagging
![Bagging图示](https://mmbiz.qpic.cn/mmbiz_jpg/0vU1ia3htaaNZQzoIUFOxc1OlswJs9dPL1tCfBLktN4z0SF6b3pATOxKicxJMQKNKIldFic9ib3UH0KRycZCEgr6Mw/?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)
