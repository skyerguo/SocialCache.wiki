# CDN and Caching

## Socially-aware caching strategy for content centric networking
Bernardini, C., Silverston, T., & Festor, O. (2014, June). Socially-aware caching strategy for content centric networking. In 2014 IFIP Networking Conference (pp. 1-9). IEEE.
### notes
CCN网络，用一些简单Social方法.
### takeaways
这篇文章的simulation和OSN的假设，能用来做较大的参考，直接用一个用户行为（我们也可以用这个）的分布，以及访问的概率来做simulation

### related work
基于OSN方法对CCN缓存策略的研究例如[ref],提出了一个考虑社交信息的新颖的缓存策略，该缓存策略提高重量级用户的权重，并将其产生的内容主动缓存在cache中。

## Improving cache performance for large-scale photo stores via heuristic prefetching scheme
Zhou, K., Sun, S., Wang, H., Huang, P., He, X., Lan, R., ... & Yang, T. (2019). Improving cache performance for large-scale photo stores via heuristic prefetching scheme. IEEE Transactions on Parallel and Distributed Systems, 30(9), 2033-2045.
### notes
用qq空间照片序列做预加载。
### takeaways
"Latency and Network Trafﬁc Trade-off" 我们能做的latency，比他们优秀多了。可以用他们类似的指标，来做network-benefit的统计。

### related work
QQPhoto at Tencent Inc. is the photo service factory that supports the popular instant message QQ application in  China. Through the analysis on it's workload, Zhou et al. unveil that even advanced caching algorithms' actual performance in the case of QQPhoto is only slightly better than the baseline. Therefore, in [Ref3] they propose to incorporate a prefetcher in the cache stack based on their observed immediacy feature that is unique to the QQPhoto workload. The evaluation results show that with appropriate prefetching, the cache hit ratio can be improved by up to 7.4%. 

## C2DN: How to Harness Erasure Codes at the Edge for Efficient Content Delivery
Juncheng Yang, Anirudh Sabnis, Daniel S. Berger, K. V. Rashmi, Ramesh K. Sitaraman. C2DN: How to Harness Erasure Codes at the Edge for Efficient Content Delivery. Proc. of NSDI'22.
### notes
CDN依旧存在2个问题：1.尽管有了CDN replication，但是cluster内部replication之间并不会同步cache内容，仍会出现content只存在单个节点的情况，进而留有单点故障的隐患2. 同时replication cluster会存在热区问题，导致cluster内部的server的write/read load不均衡
用纠删码解决问题1，用负载均衡解决问题2。
### takeaways
可以参考他们的负载均衡的方法（网络流）

## Cache management in content delivery networks using the metadata of online social networks
Abdorasoul Ghasemi and Amirhosein Ahmadia. Cache management in content delivery networks using the metadata of online social networks. IEEE CC'22.
### notes
预测一个文件的访问间隔，在短期预计还有访问的时候留存。用SIR模型预测影响力，用来计算留存间隔。LRU-social，其他都用LRU的方法（详细就是Alg. 1，3.2和3.3章节）
### takeaways
我们能赢的地方：数据集很小（4000个点+20000条边的Twitter，4000个点+80000条边的FaceBook）。生成方式很随机，比较弱。社交关系用的SIR模型比较简单，没有考虑图片的大小带来的流量问题。

### related work
[ref]中的作者将CDN和OSN视为一个多层网络，基于SIR传播模型来预测OSN中每个用户的平均传播能力，并利用用户的平均传播能力来预测来自该用户的连续社交请求的时间模式，以改进底层缓存管理机制。

# OSN

## Information-centric networking: A natural design for social network applications
Mathieu, B., Truong, P., You, W., & Peltier, J. F. (2012). Information-centric networking: A natural design for social network applications. IEEE Communications Magazine, 50(7), 44-51.
### notes
OSN+ICN。感觉就很没有实用价值，得颠覆路由器的路由逻辑
### takeaways
新推文发给所有follower

## Socially-driven learning-based prefetching in mobile online social networks
Wu, C., Chen, X., Zhu, W., & Zhang, Y. (2017). Socially-driven learning-based prefetching in mobile online social networks. IEEE/ACM Transactions on Networking, 25(4), 2320-2333.
### notes
用户朋友关系预测预加载，减少延迟。同时允许放云上训练
### takeaways
只看媒体数据。文本数据不需要prefetch

## EarlyBird: Mobile Prefetching of Social Network Feeds via Content Preference Mining and Usage Pattern Analysis
Yichuan Wang, Xin Liu, David Chu, Yunxin Liu. EarlyBird: Mobile Prefetching of Social Network Feeds via Content Preference Mining and Usage Pattern Analysis. Proc. of MobiHoc'15.
### note

### takeaways

## CPCDN: Content delivery powered by context and user intelligence
Wang, Z., Zhu, W., Chen, M., Sun, L., & Yang, S. (2014). CPCDN: Content delivery powered by context and user intelligence. IEEE Transactions on Multimedia, 17(1), 92-103.
### notes
这篇文章的主要方法是，利用社会信息知道人群的聚类特征，然后根据聚类特征设置CDN server，并向他们推送信息。更多的考虑了HTTP的加载结构，不同种类的请求（网页，视频流等），以及服务器排队问题。
我们的优势：CDN架构更现实，有考虑到上传问题，实验更真实，有考虑地理位置。同时我们考虑了用户隐私，不需要知道他们的传输内容的实际信息，不需要文本信息。
### takeaways
可以借鉴的地方：CPCDN的产生原理（大公司倾向用自己的CDN），用户访问的短效率性，主动推送。用户访问的延迟和内容差异很大。

## Track Globally, Deliver Locally: Improving Content Delivery Networks by Tracking Geographic Social Cascades
Salvatore Scellato, Cecilia Mascolo, Mirco Musolesi, Jon Crowcroft. Track Globally, Deliver Locally: Improving Content Delivery Networks by Tracking Geographic Social Cascades. Proc. of WWW'11.
### notes
使用理论social cascade，根据Twitter数据集中的地理位置建图。通过预测cascade，提前为可能地点附近的CDN预先cache
### takeaways
"内容应保存在靠近对其感兴趣的用户的服务器内，以尽量减少对网络流量的影响"。这句话引用很好用。
3.1节的地理位置建图。

### related work
In [Ref], Scellato et al. showed how to improve the cache performance of CDN by extracting the geo-social information of users from OSN.Based on the fact that social cascades can propagate in a geographically limited area, they can discern whether an item is spreading loaclly or globally, which can be used by cache replacement policies to ensure that content relevant to a cascade is kept close to the users who may be interested in it.

## Joint content replication and request routing for social video distribution over cloud CDN: A community clustering method
Hu, H., Wen, Y., Chua, T. S., Huang, J., Zhu, W., & Li, X. (2015). Joint content replication and request routing for social video distribution over cloud CDN: A community clustering method. IEEE transactions on circuits and systems for video technology, 26(7), 1320-1333.
### notes
### takeaways

## Fabrício Benevenuto, Tiago Rodrigues, Meeyoung Cha, Virgilio Almeida.Characterizing user behavior in online social networks.IMC, 09.

### note
### takeaways
### related work
In their paper [Ref], Benevenuto et al. analyzed user click-stream data extracted from typical OSN networks (Orkut, MySpace, Hi5, LinkedIn) and revealed key characteristics of OSN workloads, such as how often and for how long people connect to social networks, the type and sequence of activities that users perform on these sites.

# Others_Related

## Composite behavioral modeling for identity theft detection in online social network
Wang, C., Zhu, H., & Yang, B. (2021). Composite behavioral modeling for identity theft detection in online social networks. IEEE Transactions on Computational Social Systems.
### notes:
### takeaways: 

## Dispersing Instant Social Video Service Across Multiple Clouds
Zhi Wang, Baochun Li, Lifeng Sun, Wenwu Zhu, and Shiqiang Yang. Dispersing Instant Social Video Service Across Multiple Clouds. IEEE Transactions on Parallel and Distributed Systems 27, 3: 735–747. 2016.
### notes:

- 文章认为对于instant video content（例如抖音），由于不同视频平台有可能托管在不同云服务商，而同时不同平台之间又会由于用户行为（例如从抖音分享到微信）而进行数据交互，所以基于多平台的video数据托管优化也是一个很重要的话题。而其中最重要的困难就是，不同云平台之间数据传输数据的成本太高。
- 该文章寻求设计一种基于社交图分区的多云托管策略，该策略将用户的云提供商偏好、用户之间的内容传播以及跨云提供商之间的复制成本共同考虑在内。
  - 需要两部分数据： 
    - (1) 社交传播信息，用来做社交网络分区以及内容如何通过社交关系进行传播
    - (2) 云服务器信息，包括云服务器的位置和ISP，服务器和用户之间的关系，以及这些云服务器的资源价格
  - 具体方案：实施多云托管策略，将用户划分到不同的云提供商，这样用户可以接收到流媒体质量好的视频，同时将整体内容复制成本降到最低。他们战略性地确定哪些用户应该由哪个云提供商托管，这样 不仅可以满足用户的云提供商偏好，还可以降低跨云内容复制的成本。
### takeaways: 
