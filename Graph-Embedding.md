## 2022-07-25
### {Huang20} Jui-Ting Huang, Ashish Sharma, Shuying Sun, Li Xia, David Zhang, Philip Pronin, Janani Padmanabhan, Giuseppe Ottaviano, Linjun Yang. Embedding-based Retrieval in Facebook Search. KDD'20.

主要内容：
* 问题的提出：

Points:
* **A/B Test**: AB测试是一种随机测试/试验（_探索未知，不同于实验：测试已知_），将两个不同的东西（AB）进行假设比较。又称对照试验、双盲实验。
* embedding嵌入: also called representaion learning, 表示学习。 In essence, embedding is a way to represent a sparse vector of ids as a dense feature vector, which is also called semantic embedding in that it can often learn the semantics.
* 推荐系统：检索层retrieval layer+召回层recall layer+精度层precision layer。
    * 召回层：旨在以低延迟和低计算开销检索一组相关文献，billions or trillions of docs
    * 精度层：通过更复杂的算法和模型将最需要最重要的文件排在前面, hundreds of docs
aaa''a-100
    * EBR, Embedding Based Retrieval, 基于嵌入的检索：使用嵌入来表示查询和文档，将检索问题转换为嵌入空间中的最邻近问题。