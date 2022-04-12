📔 工作周报

部门：409时序预测小组

汇报人：张世铎

时间：3月30日-4月6日

# 本周总结

1. 在今年的ICLR上寻找时序插值、因果推断相关的最新工作成果，发现近年来做插值的基本方法或网络模型包括：GNN网络（2021），GAN网络（2018，2019），基于Dynamic Time Warping（DTW）的变式（2016，2017）。此外还大概看了看关于因果推断在时间序列中的使用。
链接：

    Multivariate Time Series Imputation with Generative Adversarial Networks (readpaper.com)

    E²GAN: End-to-End Generative Adversarial Network for Multivariate Time Series Imputation. (readpaper.com)

    kNN ensembles with penalized DTW for multivariate time series imputation (readpaper.com)

    Causal discovery from conditionally stationary time-series (readpaper.com)

2. 简单根据github给出的torch lightning模板进行初步的框架学习


# 模型摘要
## ·GNN模型
从调研结果来看，目前使用GNN模型进行插值的方法是效果最好的方法，也是最新的研究成果，关于GNN插值的主要就是最开始学长找到的那篇文章，该文章也被ICLR2022收录，从其实验评估结果来看效果确实比之前的方法要更好。

模型摘要如下：主要是RNN+GNN的两个encoder
![](images/GNN.png)

两个Encoder的定义：（具体的意义可以根据论文，等复现时再做详细学习）

Spatio-temporal Encoder


·Message-passing gates
![](images/gates.png)

·Spatio-temporal recurrent cell
![](images/RNNcell.png)

Spatial Decoder
![](images/spatialdecoder.png)

## ·GAN模型

用矩阵形式表示在不同时间T下采样获得的数据。表示如下：
![](images/matrix.png)

基本是使用GAN网络根据数据集来训练获得基本的数据分布方式。
使用训练好的GAN结合当前输入序列进行插值。（具体实现没有细看）
![](images/GAN.png)
![](images/cell.png)







