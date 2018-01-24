- PA 模型：偏好依附
  - 偏好依附可以解释生成网络中的一些scaling现象。
  - related to：node fitness; ranking; optimization; 随机游走; duplication...
- Similarity is another dimension of attraction!

### 模型梗概：一个双曲圆盘模型
- 开始圆盘是空的
- 对于每个时刻$t\geq1$, 新的结点$t$以一个随机的角度$\theta_t$加入圆盘
- 连结与其最近（最小化$s\theta_{st}$）的$m$个点

模型解析：$m$参量是点的平均度：$\bar{k}=2m$. 
与PA模型的对比：度分布$\Pi(k)$与PA模型服从相同的幂律分布：$\gamma \approx 2$。区别在于，本模型有空间**异质性**，即对于不同的结点，其度分布会非常不同（与地理位置有关）。

### 对聚集系数和幂律指数的调整
#### popularity fading
模型中，点离圆盘中心越近，它的流行度就越高
我们使点在加入圆盘之后还有远离的趋势：$r_s(t)=\beta r_s+(1-\beta)r_t$，其中$r_s=\ln s,r_t=\ln t$这个修正等同于将优化的双曲距离改成$s^\beta \theta_{st}$. 或者$s^b\theta_{st}^a,\beta=\frac{b}{a}$. 它将幂律系数变成了$\gamma= 1+\frac{1}{\beta}\geq2$
$\beta=1$：结点不移动；$\beta=0$：结点移动速度最快，都距离圆心$r_t$的位置上。