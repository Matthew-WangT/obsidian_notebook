# 求解器：
ceres solver里面定义了8种线性求解器，分别是:
1.  #DENSE_QR: 用于小规模最小二乘问题的求解
   > QR的原理是利用QR分解，减少矩阵求逆过程，从而提高求解速度。
2.  DENSE_NORMAL_CHOLESKY&SPARSE_NORMAL_CHOLESKY：cholesky分解，用于具有稀疏性的大规模非线性最小二乘问题求解
3.  DENSE_SCHUR&SPARSE_SCHUR: SCHUR分解，用于BA问题求解
4.  ITERATIVE_SCHUR: 使用共轭梯度schur求解BA问题
5.  CGNR: 使用共轭梯度法求解稀疏方程

