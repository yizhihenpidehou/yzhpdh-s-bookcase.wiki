# Data Collection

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

# Data Analysis

# Downstream task - Prediction