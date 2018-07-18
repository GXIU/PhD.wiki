# Egs

- <u>**Erdos Renyi**</u>(**Mainly in Chap 2**)

  这里用到的方法更多是概率的，而不是组合的。

  - Models

    - Basic：一个有$n$个结点的图，从所有可能的$\frac{n(n-1)}{2}$条边中，选取$m$条边连起来。
      - *Small but annoying amount of dependence*
    - fix-up：每条边$\text{i.i.d.}$地以概率$p=\frac{2m}{n(n+1)}$被连起来。

  - 性质1: 巨大集团的出现

    - $p=c/n$，$c<1$时，大多数连通集团都很小，最大的也只有$O(\log n)$的规模。

    - $c>1$时，存在$\theta(c)>0,$ 最大的集团的size $\sim\theta(c)n,$ 第二大的$\sim\log n. $ 

    - 性质1.1: 分支过程相关

      假设我们由一个点（结点$1$）开始，它以$P=\text{Binomial}(n-1,\frac{c}n)$的概率与它的邻居相连（这个概率会收敛到均值为$c$ 的泊松分布）将结点$1$的*邻居*看作他的孩子；邻居的邻居看成孩子的孩子。令$Z_k$为离结点$1$距离为$k$的结点数。那么对于比较小的$k$，$Z_k$同分支过程差不多。([分支过程](https://en.wikipedia.org/wiki/Branching_process))

      - 这样的近似在$m=o(\sqrt n)$时，集团的增长与分支过程相似度很高。
      - 而当$n=O(n^{1-\epsilon})$时，误差是集团大小的一个低阶量。