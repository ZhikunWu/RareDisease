
## 黑色素瘤研究
1.现在有100对黑色素瘤的肿瘤组织和正常对照组织，对他们进行三代测序，肿瘤组织进行Fiber-seq测序，测序深度26-30X，正常对照组织进行HiFi测序，测序深度10-15X；并对部分肿瘤样本进行micro-C数据进行测序，400 M reads；肿瘤样本已经进行了二代RNA测序；
2.利用Deepvariant和Clair3检测所有样本的Germline SNV/InDel，两个工具共同检测到的变异作为高可信的变异用于后续分析；
3.利用pbsv检测Germline SV用于后续分析，多个样本间利用Jasmine合并SV，并利用AnnotSV进行注释，鉴定LoF的SV；
4.利用Deepsomatic和ClsirS检测肿瘤样本的Somatic SNV/InDel，两个工具共同检测到的变异作为高可信的变异用于后续分析；
5.利用Severus 检测肿瘤样本的Somatic SV，其中包括DEL、INS、DUP和INV四种简单SV，还包括复杂SV；并利用AnnotSV进行注释，鉴定LoF的Somatic SV；
6.利用hifiCNV鉴定样本Germline和Somatic SNV；
7. 基于SV，鉴定LINE相关的SV，基于鉴定的SV（特别是复杂SV），鉴定肿瘤中发生的染色体碎裂事件；
8. 列用Metbat分析正常组织和肿瘤样本的5mC，鉴定正常组织和肿瘤样本显著差异的5mC位点，并鉴定到相关的Cancer相关基因；
9.基于肿瘤样本的Germline  SNV/InDel，利用Whatshap对变异进行phased分析，并标注BAM文件的haplotype，并鉴定到单倍型特异5mC位点；
10. 提取对肿瘤样本的6mA位点，用FIRE流程进行分析，鉴定肿瘤染色体可及区域；
11.检测肿瘤样本中的ecDNA，部分样本有micro-C数据同时可以检测ecDNA并验证部分结果；
12.基于micro-C数据检测肿瘤样本的TAD，loop，绘制肿瘤样本的contact的landscape；
13.基于肿瘤RNA测序数据，检测肿瘤样本的基因表达量；
14.整个肿瘤FIRE区域、基因组变异、5mC和基因表达量，分析黑色素瘤发生相关基因的调控过程；
15.绘制黑色素瘤变异、表观和contact图谱，变异包括SV、CNV、SNV/InDel，鉴定黑色素瘤相关饿driver gene；综合和深度解析肿瘤相关基因的调控机制，包括染色质可及性、DNA的contact和甲基化，鉴定LINE1和ecDNA、染色体碎裂等在肿瘤中的事情和作用；

---

## 罕见病队列遗传诊断分析流程

多中心队列，共1807个trio，253个singleton proband，进行WES测序

1. **输入遗传变异（Genetic variants）**：起始输入包括单核苷酸变异（SNV）、插入缺失（InDel）、CNV三种遗传变异。


2. **变异过滤（Variant filtering）**：测序深度大于等于10，allele blance在Alt杂合和纯合阈值为0.2和0.8；gnomAD中最大频率小于0.005（初步过滤）。


3. **变异注释（Variant annotation）**：对过滤后的变异进行功能与数据库注释。


4. **ACMG 评估（ACMG）**: 利用Alphamissense、PopEVE、SpliceAI2、PrimateAI-3D等对变异进行注释，依据 ACMG 标准对变异进行致病性相关评估与分类处理，识别P/LP。

5 经过fastVEP注释，然后用bias_2015 v3 进行自动ACMG评估，识别P/LP，结合平行的第4步得到最终的 P/LP


6. **家系类型划分与表型整合**：
* 流程分为 **Trio family**（核心家系，通常指先证者及父母）与 **Singleton proband**（单样本先证者）两条路径。

* 两条路径均引入先证者表型信息 **Proband HPO**（人类表型本体）作为联合分析输入。


7. **Exomiser 优先级排序与遗传模式筛选**：
* **Trio 路径**：结合先证者 HPO 与家系信息通过 **Exomiser** 分析，最终归类/筛选出显性（新发，*Dominant (de novo)*）、复合杂合（*Compound heterozygous*）、纯合隐性（*Homozygous recessive*）、X 连锁（*X-linked*）及线粒体（*Mitochondrial*）等遗传模式下的候选变异。


* **Singleton 路径**：结合先证者 HPO 通过 **Exomiser** 分析，并进一步结合遗传模式（**Mode of inheritance**），最终归类/筛选出显性（*Dominant*）、纯合隐性（*Homozygous recessive*）、X 连锁（*X-linked*）及线粒体（*Mitochondrial*）等模式的候选变异。

8.经过人工核验得到候选致病变异及基因
