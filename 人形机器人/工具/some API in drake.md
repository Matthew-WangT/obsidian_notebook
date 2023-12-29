# 
[CalcCenterOfMassTranslationalVelocityInWorld是Drake中的一个函数，它用于计算一个刚体系统在世界坐标系中的质心平移速度](https://en.wikipedia.org/wiki/Momentum)[3](https://www.khanacademy.org/science/physics/torque-angular-momentum/torque-tutorial/v/angular-momentum)。它的数学实现是基于角动量守恒定律，即：

���ℎ���=����=1������ℎ������������ℎ����mathbfL=sumi=1n​mi​mathbfri​timesmathbfvi​

其中，�L是系统的总角动量，��mi​是第�i个刚体的质量，��ri​是第�i个刚体的质心位置向量，��vi​是第�i个刚体的质心速度向量，�n是刚体的数量，××是向量叉乘。

由于系统的总角动量是一个常量，所以我们可以对上式求导，得到：

��������ℎ�����=����=1�����������ℎ��������������ℎ����+�����ℎ�����������������ℎ������fracdmathbfLdt=sumi=1n​mi​fracdmathbfri​dttimesmathbfvi​+mi​mathbfri​timesfracdmathbfvi​dt

由于�����=��dtdri​​=vi​，所以上式可以化简为：

��������ℎ�����=����=1������ℎ�����������������ℎ������fracdmathbfLdt=sumi=1n​mi​mathbfri​timesfracdmathbfvi​dt

由于�����=��dtdvi​​=ai​，其中��ai​是第�i个刚体的质心加速度向量，所以上式可以进一步化简为：

��������ℎ�����=����=1������ℎ������������ℎ����fracdmathbfLdt=sumi=1n​mi​mathbfri​timesmathbfai​

由于系统受到的外力矩等于系统的角动量变化率，所以我们可以将上式写成：

���ℎ���=����=1������ℎ������������ℎ����mathbfM=sumi=1n​mi​mathbfri​timesmathbfai​

其中，�M是系统受到的外力矩。

如果我们定义系统的质心位置向量为�R，系统的质心速度向量为�V，系统的质心加速度向量为�A，系统的总质量为�M，则我们有：

���ℎ���=����1�����=1������ℎ����mathbfR=frac1Msumi=1n​mi​mathbfri​

���ℎ���=��������ℎ�����=����1�����=1������ℎ����mathbfV=fracdmathbfRdt=frac1Msumi=1n​mi​mathbfvi​

���ℎ���=��������ℎ�����=����1�����=1������ℎ����mathbfA=fracdmathbfVdt=frac1Msumi=1n​mi​mathbfai​

将这些代入外力矩的公式，我们得到：

���ℎ���=����=1������ℎ������������ℎ����=����=1���(���ℎ����−���ℎ���)��������ℎ����+����=1������ℎ�����������ℎ����mathbfM=sumi=1n​mi​mathbfri​timesmathbfai​=sumi=1n​mi​(mathbfri​−mathbfR)timesmathbfai​+sumi=1n​mi​mathbfRtimesmathbfai​

由于∑�=1���(���ℎ����−���ℎ���)=0∑i=1n​mi​(mathbfri​−mathbfR)=0，所以上式可以化简为：

���ℎ���=����ℎ�����������ℎ���mathbfM=MmathbfRtimesmathbfA

这就是Drake的CalcCenterOfMassTranslationalVelocityInWorld函数的数学实现的核心公式。它利用了系统的质心位置、质心加速度和外力矩，来计算系统的质心速度。具体的代码实现可以参考。

希望这能帮助你理解Drake的CalcCenterOfMassTranslationalVelocityInWorld函数的数学实现。如果你有其他问题，欢迎继续提问。😊