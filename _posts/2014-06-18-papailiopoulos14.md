---
supplementary: http://proceedings.mlr.press/v32/papailiopoulos14-supp.pdf
title: Finding Dense Subgraphs via Low-Rank Bilinear Optimization
abstract: Given a graph, the Densest k-Subgraph (\DkS) problem asks for the subgraph
  on k vertices that contains the largest number of edges. In this work, we develop
  a novel algorithm for \DkS that searches a low-dimensional space for provably good
  solutions.  We obtain provable performance bounds that depend on the graph spectrum.  One
  of our results is that if there exists a k-subgraph that contains a constant fraction
  of all the edges, we can approximate \DkS within a factor arbitrarily close to two
  in polynomial time.     Our algorithm runs in nearly linear time, under spectral
  assumptions satisfied by   most graphs found in applications. Moreover, it is highly
  scalable and parallelizable.  We demonstrate this by implementing it in MapReduce
  and executing numerous experiments on  massive real-world graphs that have up to
  billions of edges.  We empirically show that our algorithm can find subgraphs of
  significantly higher density compared to the previous state of the art.
section: cycle-2
layout: inproceedings
series: Proceedings of Machine Learning Research
id: papailiopoulos14
month: 0
tex_title: Finding Dense Subgraphs via Low-Rank Bilinear Optimization
firstpage: 1890
lastpage: 1898
page: 1890-1898
order: 1890
cycles: false
bibtex_author: Papailiopoulos, Dimitris and Mitliagkas, Ioannis and Dimakis, Alexandros and Caramanis, Constantine
author:
- given: Dimitris
  family: Papailiopoulos
- given: Ioannis
  family: Mitliagkas
- given: Alexandros
  family: Dimakis
- given: Constantine
  family: Caramanis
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
pdf: http://proceedings.mlr.press/v32/papailiopoulos14.pdf
# Format based on citeproc: http://blog.martinfenner.org/2013/07/30/citeproc-yaml-for-bibliographies/
---
