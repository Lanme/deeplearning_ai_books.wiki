1、虽然LSTM能避免梯度弥散问题，但是不能对抗梯度爆炸问题（Exploding Gradient）。为了对抗梯度爆炸，一般会对梯度进行裁剪。梯度剪裁的方法一般有两种，一种是当梯度的某个维度绝对值大于某个上限的时候，就剪裁为上限。另一种是梯度的L2范数大于上限后，让梯度除以范数，避免过大Bengio的原文中用的另一个trick是他们的输入序列是反向输入的，也就是说实际输入模型的顺序并不是，`How are you`而是`you are How`。至于为什么这样效果更好，还是一个迷。

2、如果是彩色图片的话，就会RGB三个图像（也就是三个通道）。那么NLP中怎么利用这个多通道特征呢？有人就想了NLP中不就一个句子长度 * embed维度组成的一个二维输入吗？是这样的，刚开始我们用的都是单通道的。但是有人就提出了这样的想法：初始化两个不同的embedding，将句子用两个embedding表示出来，这样就可以有两个通道了。

时间确实是这样的，但是我们常用的是一个是随机初始化的embedding，另一个是使用预训练embedding（w2v or GloVe ...）。图为：

![pic](https://mmbiz.qpic.cn/mmbiz_png/gKaxjIx6bahwQQ65A4OecrMttu1NNzr9DjR59mBKot892wEBpVgw7HkiaA02eibNQcgfsNEeBbyV82aS9cFicAXCA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)

3、
- 刚开始训练的时候Embedding层的学习率为0，其它层的学习率为1e-3，采用Adam优化器（一开始的时候卷积层都是随机初始化的，反向传播得到的Embedding层的梯度受到卷积层的影响，相当于噪声）
- 训练1-2个epoch之后，Embedding层的学习率设为2e-4
- 每个epoch或者半个epoch统计一次在验证集的分数：
如果分数上升，保存模型，并记下保存路径；如果分数下降，加载上一个模型的保存路径，并降低学习率为一半（重新初始化优化器，清空动量信息，而不是只修改学习率----使用PyTorch的话新建一个新优化器即可）

4、将文本倒序之后训练新的模型，这样会将被截断的数据重新训练。


reference:
[1]. [pdf](https://arxiv.org/pdf/1406.1078.pdf)

[2]. [url](https://mp.weixin.qq.com/s/Q0jxUiFFbrEMhy5Sv8979A)

5、pseudo labling
https://www.analyticsvidhya.com/blog/2017/09/pseudo-labelling-semi-supervised-learning-technique/