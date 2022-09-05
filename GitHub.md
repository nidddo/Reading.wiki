* Open-Source Software engagement and participation on Github pre and during the covid-19 pandemic. DEPARTMENT OF INFORMATICS AND MEDIA, UPPSALA UNIVERSITY.Master Thesis Research. Master’s Programme in Social Sciences 对疫情爆发前后程序员在GH网站上的活动做了较多的分析，指出在Covid-19爆发期间GH上开源项目的参与与投入有增加的趋势。但我认为笔者并没有考虑到GH网站所存在的影响力、用户量的扩张趋势，推到结论的过程较为武断。

* P. S. Kochhar, D. Wijedasa and D. Lo, "A large scale study of multiple programming languages and code quality", Proceedings of the IEEE 23rd International Conference on Software Analysis Evolution and Reengineering (SANER’16), pp. 563-573, 2016
    1. LDA模型的了解，了解其原理与代码实现
    2. （unmerged）commit log的获取，并进行代码实践
    3. 从commit log中进行bug识别与分类（10%sample+keyword识别得到类别、使用SVM进行分类、人工抽样检验分类结果）
    4. 使用NBR回归模型描述一系列预测指标与结果之间的关系（选择NBR：数据本身具有较大的分散性Var>Mean），将语言的分类、bug的分类进行交叉对比，得到了较为丰富的结论

* Bissyande T.F., Lo D., Jiang L., Reveillere L., Klein J., Traon Y.L. Got issues? Who cares about it? A large scale investigation of issue trackers from GitHub. 2013 IEEE 24th International Symposium on Software Reliability Engineering (ISSRE), IEEE (2013) 使用GitHub Issue事件进行研究与分析

* M. Storey, A. Zagalsky, F. F. Filho, L. Singer and D. M. German, "How Social and Communication Channels Shape and Challenge a Participatory Culture in Software Development," in IEEE Transactions on Software Engineering, vol. 43, no. 2, pp. 185-204, 1 Feb. 2017, doi: 10.1109/TSE.2016.2584053.
本文聚焦GitHub这一软件开发者社交平台，详尽地研究了GitHub平台中软件开发者的人口统计学特征与GitHub的活动特征

* Hudson Borges, Marco Tulio Valente, “What’s in a GitHub Star? Understanding Repository Starring Practices in a Social Coding Platform,
Journal of Systems and Software”, Volume 146, 2018, Pages 112-129, ISSN 0164-1212, https://doi.org/10.1016/j.jss.2018.09.016.
本文详尽研究了GitHub star行为的含义，提出4种描述收藏数增长的模式，并对全站star数量最多的5000个项目进行定量分析

* G. Gousios, "The GHTorent dataset and tool suite," 2013 10th Working Conference on Mining Software Repositories (MSR), 2013, pp. 233-236, doi: 10.1109/MSR.2013.6624034. 对GitHub提供的rest api进行了较为详细的介绍，基于rest api设计了[GHTorrent项目](https://github.com/ghtorrent/ghtorrent.org )，用以更好地利用api中的数据（主要是排除了5000/h的请求限制），但也提出了利用rest api进行研究的一些缺陷（无法体现实体的删除信息、行为时间戳并不直观、**Pull request行为存在的一些混乱情况**，如未通过GH的merge行为，rest本身的缺陷）

* Gharehyazie, M., Ray, B., Keshani, M. et al. Cross-project code clones in GitHub. Empir Software Eng 24, 1538–1573 (2019). https://doi.org/10.1007/s10664-018-9648-z 关于GitHub网站中clone行为的研究，使用Decked工具进行克隆搜索，发现了一些结果：跨项目克隆现象十分普遍，并研究了这些克隆的来源

* Bissyande T.F., Lo D., Jiang L., Reveillere L., Klein J., Traon Y.L. Got issues? Who cares about it? A large scale investigation of issue trackers from GitHub. 2013 IEEE 24th International Symposium on Software Reliability Engineering (ISSRE), IEEE (2013) 使用GitHub Issue事件进行研究与分析，分析了Issue的类型、Issue与repo各种属性的关系、Issue的历程

* Libo Li, Frank Goethals, Bart Baesens, Monique Snoeck, "Predicting software revision outcomes on GitHub using structural holes theory", Computer Networks, Volume 114, 2017
    1.内容上
        1. 成果：对GitHub上PullRequest的结果，即accept/reject及其处理时间（software revision outcomes）进行预测
        2. 将在线用户对OSS的贡献分为feedbacks and suggestions和revision，即GH中的Issue/PullRequestComment事件与PullRequest事件
        3. 使用GitHub follow关系网、PullRequest Sender与Reciever的其他特征共同探究其与一次software revision处理结果的关系，使用Survival Analysis将社交网络关系与用户的其他特征联系起来
        4. 使用覆盖时间长度较短的数据集（13天），但以7天为一组（共六组）使用交叉验证的方式，使结果具有一定的普适性（对此也应用文献佐证）
    2. 方法上
        1. ego-centric social network analysis，Structural Hole theory，使用effective size, efficiency, Hierachy作为预测指标
        2. 统计分析方法：Survival Analysis（以Coxph为风险函数，对此进行了Literature review），交叉验证，Friedman's test，并使用AUC进行模型评估

* K. Gallaba and S. McIntosh, "Use and Misuse of Continuous Integration Features: An Empirical Study of Projects That (Mis)Use Travis CI," in IEEE Transactions on Software Engineering, vol. 46, no. 1, pp. 33-50, 1 Jan. 2020, doi: 10.1109/TSE.2018.2838131. 研究GitHub种9312个OSS对TRAVIS CI的使用与滥用，并提出了针对违反TRAVIS CI检查与去除的GRETEL工具

* H. Silva Borges and M. T. Valente, "How Do Developers Promote Open Source Projects?," in Computer, vol. 52, no. 8, pp. 27-33, Aug. 2019, doi: 10.1109/MC.2018.2888770. 研究GitHub项目的推广渠道，使用100个GitHub热门项目作为研究对象，并得到各个推广渠道的不同方面与优劣，并研究HackerNews对开源项目推广的重要性。

* Bogdan Vasilescu, Yue Yu, Huaimin Wang, Premkumar Devanbu, and Vladimir Filkov. 2015. Quality and productivity outcomes relating to continuous integration in GitHub. In <i>Proceedings of the 2015 10th Joint Meeting on Foundations of Software Engineering</i> (<i>ESEC/FSE 2015</i>). Association for Computing Machinery, New York, NY, USA, 805–816. DOI:https://doi.org/10.1145/2786805.2786850  聚焦软件编程中“软件集成”的这一步骤，利用GitHub项目中关于流程指标和结果的数据进行持续集成的辨别，同时研究了团队贡献在项目中的影响。

* M. Storey, A. Zagalsky, F. F. Filho, L. Singer and D. M. German, "How Social and Communication Channels Shape and Challenge a Participatory Culture in Software Development," in IEEE Transactions on Software Engineering, vol. 43, no. 2, pp. 185-204, 1 Feb. 2017, doi: 10.1109/TSE.2016.2584053.
notes: 作者对在线社交的不同方式对软件开发的作用与影响开展了非常多的研究，本篇文章是在其现有的研究的基础上，采用survey的方式直接对话软件开发者，探究在线社交平台对软件开发产生了什么影响、如何产生影响以及社交平台对软件开发有什么挑战。
    * 现有工作综述：community of practice的形成（潜在贡献者由接触开发项目的外围出发，逐步了解项目、提出issue，进而做出自己的贡献）；软件项目贡献：外化的（code）&隐性的（存在于载体中）；总结了不同时期的软件项目开发者的社交渠道（Fig1）
    * 数据获取方法：对9000个最近活跃的在主页写入邮箱信息的GitHub用户进行问卷发放，共收获1449条有效答卷。https://github.com/thechiselgroup/desurvey
    * 结果：软件开发者人口特征、软件开发者使用的不同交流渠道对比、社交平台对软件开发产生的挑战
        * 挑战：对软件开发者（distraction、keeping up），对交流于合作（如何获得反馈、collaborative coding）、对社群的建立于社群的参与、内容/知识管理



## 2022.7.24 9.5
### {Bao 21} Lingfeng Bao , Xin Xia , David Lo , and Gail C. Murphy. A Large Scale Study of Long-Time Contributor Prediction for GitHub Projects. IEEE TSE, 2021.
**meterial**  
* 为什么选择GitHub进行研究
* 使用GHTorrent的数据，为什么以及是如何让使用的，GH Torren的数据长什么样？这篇文章使用GHTorrent进行数据收集，收集star数量最多的917个pj，详细考察他们收集数据的方法。
* 提特征的角度，针对repo的LTC预测问题：developer profile, repository profile, developer monthly activity（用户在这个项目第一个月的活动历史，主要原因是该预测问题的问题设置，所以选择了仅仅一个月的时间）, repository monthly activity, and collaboration network
* LTC往往对。。很重要
* 对一个预测问题模型的分析角度，RQ1~4
     * RQ4的分析，先前的RQ主要是利用现有数据进行一定的发现，这一部分的cross-pj研究是为了探索模型的扩展性。文章使用的是star最多的1000个repo，然而GH中贡献者的数量服从长尾效应，只有很少一部分的repo具有较多的贡献者
* 这篇文章排除的repo以及排除repo的方式：
    * 没有编程语言信息的repo，由于其往往是与软件代码项目无关的项目
    * 没有用GH作为issue管理平台的项目，由于其无法收集到相关的信息
    * 非原创的项目，fork_from字段非空的项目
* 文章使用的分类器：We study different classifiers that are widely used in software engineering research [29], [31], [34], [36], [45], including Naive Bayes, Support Vector Machine (SVM), Decision Tree, K-Nearest Neighbor (kNN), and Random Forest
* 文章使用的评价系数 AUC

**主要内容**：


**篇章结构**：
1. Introduction： 提出核心研究对象 LTC堆OSS项目发展的重要性，再堆已有工作进行综述，同时引出已有工作的不足，使用小数据集并且只关注十分有限的信息。随后引出文章的4个RQ，介绍文章的贡献以及结构安排。
2. **experiment setup** 介绍数据集、过滤的特征、预测模型以及评估指标
3. **RQ** 对4个RQ的分析
4. 开展调查研究面向开发者
5. 意图以及需要证实的风险
6. 相关工作
7. 总结文章与未来工作

**详细要点**


**TIPS**
* LTC: 开源项目的长期贡献者，通常是经验丰富的开发人员，开发经验丰富。对项目，贡献大量代码、解决错误问题报告、理解用户需求等等很多贡献。但对项目，80%的贡献者不是长期贡献者。
* 对于一些开发人员来说，他们在项目中的首次提交时间可能早于他们的GITHUB帐户的创建时间。这可能是因为一些项目是从其他托管平台（例如GitLab、Bitbucket）迁移而来的。由于无法获得这些账号在项目中的所有活动，这篇文章将这些开发者排除在项目之外。