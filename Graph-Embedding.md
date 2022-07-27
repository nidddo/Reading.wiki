## 2022-07-25
### {Huang20} Jui-Ting Huang, Ashish Sharma, Shuying Sun, Li Xia, David Zhang, Philip Pronin, Janani Padmanabhan, Giuseppe Ottaviano, Linjun Yang. Embedding-based Retrieval in Facebook Search. KDD'20.

社交网络（如facebook）中的搜索不仅需要考虑关键字匹配/语义匹配问题，检索者信息以及检索上下文信息在为用户提供个性化检索服务中也十分重要。Facebook中的检索仍主要基于bool值的匹配，这篇文章讨论了将基于嵌入的搜索（Embedding Based Search, EBS）应用于Facebook的技术，并详细讨论了整个系统端到端优化的各种技巧和经验，包括神经网络参数调整和全堆栈优化。文章使用AB Test测试了该系统应用于FB 垂直搜索（即基于结果类型的搜索，如用户、群组、界面等）的效果。

**主要内容**：
* 问题的提出：通常的搜索分为召回和排序两个阶段，基于embedding的语义召回主要在第一阶段，它要解决的问题是如何从千万个文本中找到相关的topK个，难点一个是【准】，一个是【快】，准要求和用户+query高度的匹配，快要求从海量候选中搜索的延时低。在FB搜索中，搜索意图不仅取决于查询文本，还受到发出查询的用户和搜索者所在的上下文的严重影响。因此，脸书搜索中基于嵌入的检索不是一个文本嵌入问题，还需要理解文本、用户和上下文。同时，随着技术的发展，EBS技术已经在其他领域如语音识别、图像检索等取得了很好的效果，本文讨论将EBS技术应用于FB系统的相关技巧与经验。
* 模型
    * 模型评估：recall@K
    * 模型特征：双塔结构，两个encoder f&g+相似性方程s, 称为unified embedding。
> 其中不仅只有text embedding，还融入了location特征以及social embedding特征
> margin是很重要的，说白了这个参数是划分样本难度的，如果特别大没办法收敛，如果特别小又没区分度，(https://zhuanlan.zhihu.com/p/395200364)

    * 训练数据挖掘：
        * 使用点击样本为正样本，负样本的选择文中尝试了两个方式，其一为随机选择，另一为曝光未点击样本，前者的效果远好于后者：
实验结果显示，使用曝光未点击样本作为负样本效果要远远差于随机采样作为负样本，原因是负样本偏差：在真实的召回场景中，绝大多数负样本都是easy negative，而曝光未点击样本是hard negative，只使用hard negative学习embedding，将会使学习到的embedding偏离真实的召回场景。（https://zhuanlan.zhihu.com/p/441910564）
        * 正样本的选择：点击/曝光，点击样本是用户想要的样本，曝光样本（检索是排名器的近似，其不同点在于其可以快速执行，所有给用户留下印象的样本都是有意义的）
实验结果显示两种选择都是同样积极的

**Points**:
* **A/B Test**: AB测试是一种随机测试/试验（_探索未知，不同于实验：测试已知_），将两个不同的东西（AB）进行假设比较。又称对照试验、双盲实验。
* embedding嵌入: also called representaion learning, 表示学习。 In essence, embedding is a way to represent a sparse vector of ids as a dense feature vector, which is also called semantic embedding in that it can often learn the semantics.
* 推荐系统：检索层retrieval layer+召回层recall layer+精度层precision layer。
    * 召回层：旨在以低延迟和低计算开销检索一组相关文献，billions or trillions of docs
    * 精度层：通过更复杂的算法和模型将最需要最重要的文件排在前面, hundreds of docs
    * EBR, Embedding Based Retrieval, 基于嵌入的检索：使用嵌入来表示查询和文档，将检索问题转换为嵌入空间中的最邻近问题。
* **positive/negative samples**机器学习问题中的正负样本、难易样本hard/easy：
    * 正样本： 与真值对应的目标类别来说该样本为正样本。
    * 负样本： 与真值不对应的其他所有目标类别来说该样本为负样本。
    * 困难样本： 预测时与真值标签误差较大的样本。
    * 简单样本： 预测时与真值标签误差较小的样本
* 超参数：超参通常指在算法或模型开始之前必须确定，无法在计算过程中更新的参数


## 2022-07-27
### {Guo21} Huifeng Guo, Bo Chen, Ruiming Tang, Weinan Zhang, Zhenguo Li, Xiuqiang He. An Embedding Learning Framework for Numerical Features in CTR Prediction. KDD'2021.

感想：这篇文章是华为Noah's Ark Lab与上海交通大学合作的项目。