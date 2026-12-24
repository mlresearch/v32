---
title: Joint Inference of Multiple Label Types in Large Networks
abstract: We tackle the problem of inferring node labels in a partially labeled  graph
  where each node in the graph has multiple label types and  each label type has a
  large number of possible labels.  Our primary  example, and the focus of this paper,
  is the joint inference of label  types such as hometown, current city, and employers,
  for users  connected by a social network.  Standard label propagation fails to  consider
  the properties of the label types and the interactions  between them.  Our proposed
  method, called EdgeExplain, explicitly  models these, while still enabling scalable
  inference under a  distributed message-passing architecture.  On a billion-node
  subset of the Facebook social network,  EdgeExplain significantly outperforms label
  propagation for several  label types, with lifts of up to 120% for recall@1 and
  60% for  recall@3.
section: cycle-2
layout: inproceedings
series: Proceedings of Machine Learning Research
id: chakrabarti14
month: 0
tex_title: Joint Inference of Multiple Label Types in Large Networks
firstpage: 874
lastpage: 882
page: 874-882
order: 874
cycles: false
bibtex_author: Chakrabarti, Deepayan and Funiak, Stanislav and Chang, Jonathan and Macskassy, Sofus
author:
- given: Deepayan
  family: Chakrabarti
- given: Stanislav
  family: Funiak
- given: Jonathan
  family: Chang
- given: Sofus
  family: Macskassy
date: 2014-06-18
number: 2
address: Beijing, China
publisher: PMLR
container-title: Proceedings of the 31st International Conference on Machine Learning
volume: '32'
genre: inproceedings
issued:
  date-parts:
  - 2014
  - 6
  - 18
pdf: http://proceedings.mlr.press/v32/chakrabarti14.pdf
# Format based on citeproc: http://blog.martinfenner.org/2013/07/30/citeproc-yaml-for-bibliographies/
---
