* Open-Source Software engagement and participation on Github pre and during the covid-19 pandemic. DEPARTMENT OF INFORMATICS AND MEDIA, UPPSALA UNIVERSITY.Master Thesis Research. Master’s Programme in Social Sciences 对疫情爆发前后程序员在GH网站上的活动做了较多的分析，指出在Covid-19爆发期间GH上开源项目的参与与投入有增加的趋势。但我认为笔者并没有考虑到GH网站所存在的影响力、用户量的扩张趋势，推到结论的过程较为武断。

* P. S. Kochhar, D. Wijedasa and D. Lo, "A large scale study of multiple programming languages and code quality", Proceedings of the IEEE 23rd International Conference on Software Analysis Evolution and Reengineering (SANER’16), pp. 563-573, 2016

* Bissyande T.F., Lo D., Jiang L., Reveillere L., Klein J., Traon Y.L. Got issues? Who cares about it? A large scale investigation of issue trackers from GitHub. 2013 IEEE 24th International Symposium on Software Reliability Engineering (ISSRE), IEEE (2013) 使用GitHub Issue事件进行研究与分析

* [FSE'14] A large scale study of programming languages and code quality in github 使用回归分析的方式进行code quality的研究，使用LDA对project应用领域进行标记，可以学习其对GH数据集进行处理的方式

* M. Storey, A. Zagalsky, F. F. Filho, L. Singer and D. M. German, "How Social and Communication Channels Shape and Challenge a Participatory Culture in Software Development," in IEEE Transactions on Software Engineering, vol. 43, no. 2, pp. 185-204, 1 Feb. 2017, doi: 10.1109/TSE.2016.2584053.
本文聚焦GitHub这一软件开发者社交平台，详尽地研究了GitHub平台中软件开发者的人口统计学特征与GitHub的活动特征

* Hudson Borges, Marco Tulio Valente, “What’s in a GitHub Star? Understanding Repository Starring Practices in a Social Coding Platform,
Journal of Systems and Software”, Volume 146, 2018, Pages 112-129, ISSN 0164-1212, https://doi.org/10.1016/j.jss.2018.09.016.
本文详尽研究了GitHub star行为的含义，提出4种描述收藏数增长的模式，并对全站star数量最多的5000个项目进行定量分析

* G. Gousios, "The GHTorent dataset and tool suite," 2013 10th Working Conference on Mining Software Repositories (MSR), 2013, pp. 233-236, doi: 10.1109/MSR.2013.6624034. 对GitHub提供的rest api进行了较为详细的介绍，基于rest api设计了[GHTorrent项目](https://github.com/ghtorrent/ghtorrent.org )，用以更好地利用api中的数据（主要是排除了5000/h的请求限制），但也提出了利用rest api进行研究的一些缺陷（无法体现实体的删除信息、行为时间戳并不直观、**Pull request行为存在的一些混乱情况**，如未通过GH的merge行为，rest本身的缺陷）

* Gharehyazie, M., Ray, B., Keshani, M. et al. Cross-project code clones in GitHub. Empir Software Eng 24, 1538–1573 (2019). https://doi.org/10.1007/s10664-018-9648-z 关于GitHub网站中clone行为的研究，使用Decked工具进行克隆搜索，发现了一些结果：跨项目克隆现象十分普遍，并研究了这些克隆的来源
