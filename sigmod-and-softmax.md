### sigmod求导

sigmod公式：
$$
y = \frac{1}{1+e^{-x}}
$$
sigmod求导：
$$
y' = \frac{\partial y}{\partial x} = \frac{0*(1+e^{-x})-{1*(1+e^{-x})}^{'}}{(1+e^{-x})^{2}} \\
=\frac{e^{-x}}{(1+e^{-x})^{2}} \\
= y*(1-y)
$$


### softmax求导

softmax公式：
$$
y = \frac{e^{z_j}}{\sum _k e^{z_k}}
$$
softmax求导：
$$
y' = \frac{\partial y}{\partial x} \\
$$

$$
j==k: \\
y' = \frac{(e^{z_j})' \cdot \sum_k e^{z_k} - e^{z_j} \cdot e^{z_j}}{(\sum_k e^{z_k})^{2}} \\
=\frac{e^{z_j}}{\sum_k e^{z_k}} - \frac{e^{z_j}}{\sum_k e^{z_k}} \cdot \frac{e^{z_j}}{\sum_k e^{z_k}} \\
=y(1-y)
\\
$$


$$
j≠k: \\
y' = \frac{0 \cdot \sum_k e^{z_k} - e^{z_j} \cdot e^{z_i}}{(\sum_k e^{z_k})^{2}} \\
= - \frac{e^{z_j}}{\sum_k e^{z_k}} \cdot \frac{e^{z_i}}{\sum_k e^{z_k}} \\
=-y_i*y_j
$$
