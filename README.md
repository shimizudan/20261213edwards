# Edwards 曲線の群構造を Julia で視覚化する

楕円曲線暗号（Ed25519）で使われる **Edwards 曲線** $x^2 + y^2 = 1 + d\,x^2y^2$ の群構造を、Julia で図とアニメーションにして調べたノートブックです。

👉 **[nbviewer で見る](https://nbviewer.org/github/shimizudan/20261213edwards/blob/main/edwards_curve_group.ipynb)**

## 内容

1. **加法公式**：単位元 $(0,1)$、逆元 $(-x,y)$。$d$ によって曲線の形がどう変わるか、群の公理を数値で確かめる
2. **作図で見る足し算**：$P, Q, (0,-1)$ を通る双曲線ともう 1 点で交わった点を、$y$ 軸で折り返すと $P+Q$ になる（アニメーション付き）
3. **Montgomery 曲線との対応**：$u=(1+y)/(1-y),\ v=u/x$
4. **$nP$ の軌道**
5. **有限体 $\mathbb{F}_p$ 上の Edwards 曲線**：点の位数、Cayley 表、群の構造（$\mathbb{Z}/3 \times \mathbb{Z}/12$ の例）、離散対数問題
6. **Ed25519**：基点 $B$ と位数 $\ell$ を `BigInt` で確かめ、鍵を生成する

## 実行するには

Julia 1.10 以降と IJulia で動きます。

```julia
using Pkg
Pkg.add(["Plots", "IJulia"])
Pkg.add(url="https://github.com/ujimushi/PlotsGRBackendFontJaEmoji.jl")  # 図の日本語表示用
```
