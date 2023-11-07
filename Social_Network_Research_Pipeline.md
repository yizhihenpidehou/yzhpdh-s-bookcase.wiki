# Data Collection

Gjoka, Minas, et al. "Practical recommendations on crawling online social networks." IEEE Journal on Selected Areas in Communications 29.9 (2011): 1872-1892.
【对比了爬取社交网络图的不同方法，发现与普通的广度优先搜索算法和随机游走算法相比，重加权随机游走的采样方法可以有效实现无偏采样. 】

1. Ding, C., Chen, Y., & Fu, X. (2013, October). Crowd crawling: Towards collaborative data collection for large-scale online social networks. In Proceedings of the first ACM conference on Online social networks (pp. 183-188).
【本论文的主要贡献有三方面。首先，我们提出并阐述了众包爬取，这是一种用于在线社交网络的分布式数据收集框架。其次，我们设计了一个实用的众包爬取系统，该系统能够高效可靠地工作。第三，我们实现了众包爬取的原型，并在PlanetLab上进行了部署。我们使用了一个可行的微博爬取示例来评估众包爬取的原型。】

2.  Mondal, M., Viswanath, B., Clement, A., Druschel, P., Gummadi, K. P., Mislove, A., & Post, A. (2012, December). Defending against large-scale crawls in online social networks. In Proceedings of the 8th international conference on Emerging networking experiments and technologies (pp. 325-336).
【抗测绘，抵御爬虫】

3. Founta, A., Djouvas, C., Chatzakou, D., Leontiadis, I., Blackburn, J., Stringhini, G., ... & Kourtellis, N. (2018, June). Large scale crowdsourcing and characterization of twitter abusive behavior. In Proceedings of the international AAAI conference on web and social media (Vol. 12, No. 1).
【优化标注流程，对众包过程进行迭代优化的方法；本文对Twitter上的滥用行为进行了为期八个月的研究，涵盖了不同形式的滥用行为，提出了一种增量和迭代的方法，利用众包的力量标注大量推文，并应用了一系列与滥用相关的标签。研究发现了虐待相关的推文标签集，并对8万条带有注释的推文进行了特征化，公开提供该数据集以供进一步的科学探索。同时，文章讨论了社交媒体中滥用行为对研究人员和从业者构成的挑战，包括确定什么样的行为构成滥用、由人类控制的账户与机器人的不同以及行为的相对稀有性等。针对这些挑战，需要开发新的技术来识别和应对社交媒体中的滥用行为。】

4. Ding, J., Liu, Z., Xiao, S., Chen, Y., Li, Y., Jin, D., & Uhlig, S. (2018). Beyond the click: a first look at the role of a microblogging platform in the web ecosystem. IEEE Transactions on Network and Service Management, 16(2), 743-754.
【数据集来自于合作运营商；】

5. Feng, S., Wan, H., Wang, N., Li, J., & Luo, M. (2021, October). Twibot-20: A comprehensive twitter bot detection benchmark. In Proceedings of the 30th ACM International Conference on Information & Knowledge Management (pp. 4485-4494).
【众包+API+数据集有效性评估；主动构建一个社交网络中用于机器人检测的数据集. 他们首先使用Twitter提供的API，以宽度优先遍历的方式，将选取的一批种子用户作为起点，根据这批种子用户的社交关系不断向外拓展爬取相关用户账号的个人信息、语义信息和领域信息，且不要求选定的用户遵循任何限制.最后文章通过众包的方式对爬取到的数据按照设定好的规则进行两轮标定.最后他们对比当前数据集中的机器人账户的特征与以往工作中总结的Twitter机器人账号的特征是否一致，从而评估该数据集的质量.】

6. Wang, Y., Ling, C., & Stringhini, G. (2023). Understanding the Use of Images to Spread COVID-19 Misinformation on Twitter. Proceedings of the ACM on Human-Computer Interaction, 7(CSCW1), 1-32.
【构建一个错误信息图像数据集，这些图像来源于Twitter上的包含图片的与COVID-19相关的推文.他们的做法是利用Twitter API从COVID-19相关标签下爬取大量相关推文，接下来利用哈希和聚类方法将视觉上相似的图片进行分组，最后由两位研究者进行手工标注.首先两位标注者将图片集合分为有信息图片与无信息图片，有无信息的标准在于图片中是否包含与COVID-19相关的视觉线索，随后根据这些有信息图片，他们确定了五种类型的错误信息标准，只要待标定图片符合其中任一标准就会被打上包含不准确信息图片的标签.】

7. Paschalides, D., Stephanidis, D., Andreou, A., Orphanou, K., Pallis, G., Dikaiakos, M. D., & Markatos, E. (2020). Mandola: A big-data processing and visualization platform for monitoring and detecting online hate speech. ACM Transactions on Internet Technology (TOIT), 20(2), 1-21.
【论文中提出了一个检测和可视化网络上的仇恨言论的数据采集过程，通过Twitter的流数据接口获取推文数据，获取的推文数据进行清理和规范化处理,包括去除URL、标点符号,扩展缩写词,标准化话题标签等,以便后续的仇恨言论检测模块使用，使用自然语言处理技术进行情感分析,以及传统机器学习和深度学习模型对文本进行仇恨言论分类，用LDA话题模型技术对被检测为仇恨言论的文本进行话题分类,如性、种族、宗教等.】

8. Nakajima, K., & Shudo, K. (2023). Random walk sampling in social networks involving private nodes. ACM Transactions on Knowledge Discovery from Data, 17(4), 1-28.
【现有的OSN网络中存在私有节点，这些私有节点的邻居信息是无法被访问的，为了减少私有节点对马尔可夫性的破坏，他们提出了一个偏差估计器，用于估计由私有节点引起的网络大小、平均程度和节点标签密度的偏差，通过重新加权每个样本节点,减小了现有估计器中私密节点带来的偏差.】


# Data Analysis
 Account Reciprocity是一个频繁出现的标题（本质是社会关系）

1. Chen, Y., Hu, J., Xiao, Y., Li, X., & Hui, P. (2020). Understanding the user behavior of foursquare: A data-driven study on a global scale. IEEE Transactions on Computational Social Systems, 7(4), 1019-1032.
【foursquare爬虫；探讨了基于地理位置的社交网络，通过对Foursquare中6000多万用户进行行为研究，他们发现Foursquare网络中用户的双向关系呈现适中的水平，不仅如此通过对该网络结构的最大强连通分量与最大弱连通分量的研究，他们发现Foursquare上的大多数用户与其他用户是弱连接的.不仅如此，他们利用Foursquare中用户的tip信息进一步从时空维度揭示用户的行为模式，从发布内容维度分析用户行为中潜藏的情感倾向】

2. Lima, A., Rossi, L., & Musolesi, M. (2014, May). Coding together at scale: GitHub as a collaborative social network. In Proceedings of the international AAAI conference on web and social media (Vol. 8, No. 1, pp. 295-304).
【gharchive + 分析角度（社交互惠、用户活跃度与欢迎程度的关系、活动和合作的地理特征）；探讨了GitHub作为社交网络和开源社区的双重性质，发现GitHub中的社交属性大多呈现幂律分布[]的规律.而与传统的在线社交网络不同之处在于GitHub上的社交关系90.4%是单向的，而Flicker中只有32%是单向的，由此说明了用户在GitHub中建立双向的社交联系的意识不是非常强烈，这可能是因为GitHub作为一个代码协作平台，其中的用户更注重与代码仓库的交互】

3. Claes, M., Mäntylä, M. V., Kuutila, M., & Adams, B. (2018, May). Do programmers work at night or during the weekend?. In Proceedings of the 40th International Conference on Software Engineering (pp. 705-715).
【编写了自定义脚本，从所有代码存储库中提取提交（代码更改）、相关的时间戳和作者的列表;86个大型开源软件项目和1个工业项目的提交活动的时间戳进行分析，发现软件工程师的工作时间并不规律，且与工作性质和项目需求有关.他们首先利用从相关企业获得的开发数据分析软件开发者在一周中的不同天数和一周中的不同小时数中，提交次数的分布情况，总结他们的开发模式.在此基础上，他们探索例如项目类型、时间推移等因素对开发模式影响，发现虽然90%的项目有类似的工作时间，但从较大的工作日内完成的提交量的偏差可以总结出项目之间的工作模式差异仍然相当大.】

4. Gilani, Z., Farahbakhsh, R., Tyson, G., & Crowcroft, J. (2019). A large-scale behavioural analysis of bots and humans on twitter. ACM Transactions on the Web (TWEB), 13(1), 1-23.
【**构建、预处理数据集twitter bot数据集;** 提供了对OSN中机器人的分析，并通过手工标注的方式提供了一个Twitter平台上的人类/机器人标签数据集.随后他们分别从机器人生成的内容和机器人诱发的网络流量类型两个角度出发识别机器人的活动模式以及与人类用户相比的异常之处.他们分别对比了100K与10M大小的Twitter转发引用图在保留机器人连接与移除机器人连接这两种情况下的差距，最后分析得出虽然人类用户对社交网络的内容产生更加重要，但是机器人用户对于信息的传播有着难以替代的地位.
】

5. Gao, Y., Sang, J., Fu, C., Wang, Z., Ren, T., & Xu, C. (2020). Metadata connector: Exploiting hashtag and tag for cross-OSN event search. IEEE Transactions on Multimedia, 23, 510-523.
【 提出跨OSN多模态信息整合。他们的基本做法是绘制每个平台下话题标签，他们发现这些OSN平台将话题标签作为OSN索引内容的常用工具，同时不同OSN平台下的话题标签之间既有重复性又有多样性，因此这些发现启发他们利用不同OSN平台下话题标签之间内部语义结构抽象出相应的底层主题，为他们后续进行跨平台信息整合提供了重要的线索.】





# Downstream task - Prediction

1. Alan Mislove, Bimal Viswanath, Krishna P. Gummadi, Peter Druschel. You Are Who You Know: Inferring User Profiles in Online Social Networks. Proc. of ACM WSDM, 2010.
【受到图上社区检测算法的启发，设计了一个用户属性推测算法，仅需要输入20%的用户子集和该用户的社交网络图，就能以95%的准确率推断出剩下的属于该大学的剩余用户，在入学年份、专业等用户属性信息的推断能力上也优于其他方法. 】

2. Jitao Sang, Ming Yan, Changsheng Xu. Understanding Dynamic Cross-OSN Associations for Cold-Start Recommendation. IEEE Transactions on Multimedia, 2018, 20(12):3439-3451.
【跨站动态建模，受用户行为大多分布在不同OSN中这一线索的启发，提出了一个动态跨社交网络关联挖掘的框架.只需要利用用户在Twitter上的动态行为模式，可以预测用户在YouTube上的偏好，为视频推荐冷启动问题提供帮助.】

3. Nur Al Hasan Haldar, Jianxin Li, Mark Reynolds, Timos Sellis, Jeffrey Xu Yu. Location prediction in large-scale social networks: an in-depth benchmarking study. VLDB Journal, 2019, 28(5): 623-648.
【总结了不同类型的地理位置预测模型在不同上下文情况（不同社交网络、用户类型、地点稀疏性）下的性能差异，得出的结果表明预测的准确性严重依赖领域信息的丰富程度；且利用新预测节点的位置迭代更新，可以预测其他节点的位置，基于这种思想的全局推断技术对于稀疏图来讲是更有效的工具.】

4. Zhilong Chen, Hancheng Cao, Huangdong Wang, Fengli Xu, Vassilis Kostakos, and Yong Li. Will You Come Back / Check-in Again? Understanding Characteristics Leading to Urban Revisitation and Re-check-in. Proc. ACM Interact. Mob. Wearable Ubiquitous Technol., 2020, 4(3): Article 76.【foursquare数据+北京的数据+数据预处理；通过分析用户重新访问和重新签到之间的区别和共性.他们发现POI的受欢迎程度在重访问率方面起着主导作用, 不仅如此，在观察某个地方的有人重新签到时，其他人可能会产生从众心理，从而导致一个地点的重新签到行为.经过观察分析，他们抽取出POI层面和用户层面的多维特征，并且设计了一个模型用于预测用户是否会重新访问或者重新签到，分别取得了92%和82%的最优效果. 】

5.  Shangbin Feng, Herun Wan, Ningnan Wang, Jundong Li, Minnan Luo. SATAR: A Self-supervised Approach to Twitter Account Representation Learning and its Application in Bot Detection. Proc. of ACM CIKM, 2021.
【推特机器人检测；提出了一个自监督学习框架用于预测不断进化的机器人账号，通过使用用户在Twitter上产生的语义、属性和领域信息，尽可能捕捉到不同类型的机器人用户，避免陷入单一类型机器人账号.】

6. Duan, C., Fan, W., Zhou, W., Liu, H., & Wen, J. (2023, October). CLSPRec: Contrastive Learning of Long and Short-term Preferences for Next POI Recommendation. In Proceedings of the 32nd ACM International Conference on Information and Knowledge Management (pp. 473-482).
【通过共享编码器和对比学习的方式,改进了长短期偏好建模.具体来讲，他们基于用户的长短期交互序列,构建了对比学习范式，通过短期序列增强用户表示，并采用自注意力机制聚合用户轨迹偏好,用于POI预测.】


