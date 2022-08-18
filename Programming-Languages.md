## {Shrestha'20} Here We Go Again: Why is It Difficult for Developers to Learn Another Programming Language? Proc of ICSE, 2020.  
**Date** 2022-08-15  
**Author** Shrestha, Nischal and Botta, Colton and Barik, Titus and Parnin, Chris.   
**Keywords** Programming language transicion, Stack Overflow, semi-structured interview  

**meterial**
* Numerous stories on language transitions suggest that even experienced programmers have difficulty learning new languages.

**主要内容** 
程序员的固有经验是否会对其进行新语言的学习造成干扰？文章在会造成干扰的前提假设下，使用Stack Overflow数据集对18种编程语言进行了探究，在450个问题中发现了276个干扰实例。文章进一步对这种干扰的成因进行研究，对16个专业程序员进行半结构化访谈，采访发现这种干扰源于程序员在学习实践中未能成功将新编程语言与现有知识建立联系。在得到以上结论的基础上，文章还对研究成果面向不同身份的成员进行了implication insights讨论。

**篇章结构**

**(0)Prelude** 序言，通过Peter Norvig之口提出观点：对专家而言，学习新编程语言式困难的。  
**(1)Introduction** 首先举了三个在学习新编程语言过程中遇到困难的例子；其次援引心理学和神经科学的观点，当旧信息与新信息交互时，可能会出现混淆，并使用该语境下的实例进行进一步说明；随后提出文章核心假设，并介绍文章的研究方法；最后，分三点呈现文章结论。  
**(2)Methodology**  介绍文章使用的调查方法，提出层次递进的三个RQ，介绍不同RQ所使用的研究方法  
**(3)Results** 在这部分分别介绍了三个RQ的讨论结果  
**(4)Limitations** 在这个部分作者讨论了上述研究过程中存在的限制  
**(5)Related Work** 在这个部分讨论了相关工作  
**(6)Discussion and Design Implications** 向技术作者、工具匠和编程语言设计师介绍设计含义，这将有助于减少程序员遇到的一些干扰困难。  
**(7)Conclusion**

**详细要点**

* **问题引入** 文章首先举了三个在学习新编程语言过程中遇到困难的例子；其次援引心理学和神经科学的观点，当旧信息与新信息交互时，可能会出现混淆，并使用该语境下的实例进行进一步说明；随后提出文章核心假设，固有知识会对新语言学习造成混淆。  
* **实验研究** 文章以递进的三个层次的RQ展开对文章核心问题的讨论。
    1. **RQ1 讨论这种干扰现象是否存在。**  
**方法** 为探究这个问题，文章使用SO数据集，收集了问题描述中出现两个语言对的posts（即问题），其中共有15组语言对，对每一个pair，文章选取30组posts作为详细数据研究分析的随机样本，在选取过程中手动排除了两个语言间没有显示链接的post；随后，判断post中所假设的两种语言联系的正确与否，并分别计算15对语言pair的30条post的平均正确率，并以此作为判断跨语言干扰和促进的证据。  
**讨论** 在450个posts中，文章发现了276个（61%）将两种语言错误关联的posts，这表明混淆情况的存在性与普遍性，证明了先前提出的假设。文章在此基础上简单讨论了不同语言posts正确率的差别，并重点介绍了三个示例，其中两个涉及语法和概念之间的干扰，一个涉及使类型推断更容易使用的简化。
    2. **RQ2 研究有经验的程序员是如何进行新语言学习的。**  
**方法** 文章对16个近期进行新编程语言学习的专业程序员进行了半结构化访谈，并对访谈结果进行总结。  
**讨论** 有经验的程序员在进行新语言学习时往往呈现出3点特征：(1)自主学习(2)Just-in-time Learning，仅关注特定实践中所需要的语法知识(3)将新语言与旧语言建立联系
    3. **RQ3 有经验的程序员在学习新语言时会面临什么困难？**  
**方法** 同2，作者对受访者的回答进行了分类研究与串联组织。  
**讨论** 总结了5点困难：抑制旧习惯、重新思考程序、找到和使用适当的文档、为新范式重新准备、改变心态。
* **深入讨论** 针对上述研究中的发现结果，作者对程序员、编程语言设计者/文档设计者、研究人员等角色提出了4点implication，以减少新语言学习中的固有经验混淆问题。建议如下：对不同编程语言的知识转移问题设计文档，在编程语言内部构建自动化工具按需提供反馈机制，学习新编程语言时有意识地了解该语言的语义、语法，编程语言生态系统的构建。

**个人感想**  
为帮助读者理解文章所提出的原始假设，文章设计了一个序言部分，通过Peter Norvig之口提出观点，并在intro部分引用三个在学习新编程语言过程中遇到困难的实例；其次援引心理学和神经科学的观点，当旧信息与新信息交互时，可能会出现混淆，并使用该语境下的实例进行进一步说明。  
同时，由于RQ1与RQ2、3使用不同的研究方法，在篇章结构设计上文章在methodology小节中提出三个RQ以及所使用的两种研究方法，并在Result小节对三个RQ的研究结果进行具体分析。  
此外，文章并没有使用大数据集，而是进行了抽样筛查，较小数据集也方便作者进行手工筛查；同时，文章只选取了16个编程人员进行访谈，同样的，较少的受访人数也方便作者对他们的观点进行整理。但这种方式也存在一定的局限性，文章在Limitation小结中对这种处理方式的局限性与作者的权衡取舍进行了具体的分析。  
最后，文章对研究结果提出了4点insight，对研究内容的意义进行了升华总结。

**补充内容**
* **Kotlin与Java** 
Kotlin与Java相兼容，即Java所使用的库/Java代码可以在Kotlin程序中使用
    > 1、Kotlin（科特林）是一个用于现代多平台应用的静态编程语言，由 JetBrains 开发。 2、Kotlin可以编译成Java字节码，也可以编译成JavaScript，方便在没有JVM的设备上运行。 3、除此之外Kotlin还可以编译成二进制代码直接运行在机器上（例如嵌入式设备或 iOS）。[source](https://baike.baidu.com/item/Kotlin/1133714)
* **半结构式访谈** 是介于非结构式和全结构式中间的一种访谈形式，是按照一个粗线条式的访谈提纲而进行的非正式访谈形式。在这种访谈中，访谈者可以根据访谈的实际情况灵活地做出必要的调整，至于提问的方式和顺序、访谈对象回答的方式、访谈记录形式以及访谈时间、地点等都没有具体的要求，均由访谈者根据情况灵活处理。[source](https://www.sohu.com/a/576286377_120632875)
* **Empirical Research** Empirical research is defined as any study whose conclusions are exclusively derived from concrete, verifiable evidence. The term empirical basically means that it is guided by scientific experimentation and/or evidence. Likewise, a study is empirical when it uses real-world evidence in investigating its assertions. [source](https://research.com/research/what-is-empirical-research#:~:text=Empirical%20research%20is%20defined%20as%20any%20study%20whose,it%20uses%20real-world%20evidence%20in%20investigating%20its%20assertions.)


## {Fulton'21} "Benefits and Drawbacks of Adopting a Secure Programming Language: Rust as a Case Study." Proc of SOUPS, 2021.  

**Date** 2022-08-17  
**Author** Kelsey R. Fulton, Anna Chan, Daniel Votipka, Michael Hicks and Michelle L. Mazurek.  
**Keywords** 

**meteriral**
* Relatively recently, Google developed Go [14] and Mozilla developed Rust [33] to be practical but secure alternatives to C and C++; these languages aim to be fast, low-level, and type- and memory-safe [34,40].
* Rust and Go have been rising in popularity—IEEE’s 2019 Top Programming languages list ranks them 17 and 10, respectively—but C and C++ continue to occupy top spots (3 and 4).
* While Go is extremely popular, Rust’s popularity has also risen sharply in the last few years [9,15,34,39,46].

**主要内容** Rust语言的开发是为了解决常见且可能造成破坏性的内存安全相关漏洞，但使用新语言也会带来一定的麻烦和复杂。文章使用便结构化访谈与问卷调查相结合的方法探究Rust语言使用的好处与挑战。

**篇章结构**
1. **Introduction** 介绍文章的核心内容  
对Rust语言与Go语言引入的背景、与当前的流行度进行简要的介绍；介绍文章的研究方法；对文章的研究结果进行概括。
2. **Background**  
本节介绍了Rust的基本设置以及它如何实现这些好处。
3. **Method**  
介绍开展研究所使用的方法。介绍了半结构化采访以及问卷调查的基本情况，包括受访者选取、调查程序/步骤、数据分析方法，并简要分析了研究方法存在的限制。
4. **Participants** 这一部分介绍了接受interview/survey的受访者/调查者的个人情况。
5. **How is Rust Being Used**
6. **Benefits and Drawbacks of Rust** Rust与语言技术方面、语言学习、Rust生态系统以及Rust对开发的影响相关的优缺点
7. **Organizational adoption of Rust**
8. **Disscussion and Recommendations**
9. **Related work**
10. **Conclusion**

**详细要点**

**个人感想**
问题的设置：How is Rust being used? Application, Popularity, Porting and interoperating, Unsafe Block

**补充内容**
* **SOUPS** Symposium On Usable Privacy and Security, USENIX出版社，CCF-C 网络与信息安全方向会议
* **Krippendorff**

## {Zhu22} Shuofei Zhu, Ziyi Zhang, Boqin Qin, Aiping Xiong, Linhai Song. Learning and programming challenges of rust: a mixed-methods study. Proc of ICSE, 2022.

