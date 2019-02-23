这是一个姿态生成行人的项目

首先下载数据集 可以通过链接或者命令
cd datasets
首先进入datasets文件夹
./run_convert_market.sh 下载market数据集
./run_convert_DF.sh下载DF数据集

这个首先看其路径对不对 

下载模型直接通过下面命令进行下载不同的模型
run run_market_train.sh/run_DF_train.sh
此时模型要放在自己设定的目录下

训练
run run_market_train.sh/run_DF_train.sh

测试
run run_market_test.sh/run_DF_test.sh

总结：
这个项目遇到很多困难
1、首先是数据集的问题，它用一个独特的方法执照数据集（.tfrecord）文件，对这个文件比较陌生，所以一开始一直没有突破口。
2、对于框架的不理解，对于代码的不熟悉 随着自己的知识储备慢慢积累了经验
3、代码的改进问题一直做的不好 主要的这两个框架的一起训练。
