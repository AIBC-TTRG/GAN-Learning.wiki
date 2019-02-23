首先下载它的数据集和stage-I、stage-II 的模型放在其文件夹下
mkdir datasets
cd datasets/

训练和测试前，需要把相关的路径设置好，避免发生不必要的错误，
为此我把它的路径打印出来 哈哈哈哈
print('data_dir')
print(data_dir)
下面开始叙述项目过程

第一步 训练孪生结构网络中图像编码和身份验证器
图像x 是用 RES-NET50编码，

python baseline.py -b 256 -j 4 -d market1501 -a resnet50 --combine-trainval \
					--lr 0.01 --epochs 100 --step-size 40 --eval-step 5 \
					--logs-dir /path/to/save/checkpoints/
注意要下载第一阶段基准的模型

测试的命令
python baseline.py -b 256 -d market1501 -a resnet50 --evaluate --resume /path/of/model_best.pth.tar

第二 FD-GAN预训练

然后使用预先训练的网络权重来初始化阶段II中的E，V和身份鉴别器。 在第二阶段，E和V的参数是固定的。 然后，我们训练G，身份鉴别器Did，并使用方程式中的总体目标L构造鉴别器Dpd
固定行人encoder和身份识别分类器的网络参数，将判别器和生成器加入（二者是轮流训练的），进行训练

训练的命令：
python train.py --display-port 6006 --display-id 1 \
	--stage 1 -d market1501 --name /directory/name/of/saving/checkpoints/ \
	--pose-aug gauss -b 256 -j 4 --niter 50 --niter-decay 50 --lr 0.001 --save-step 10 \
	--lambda-recon 100.0 --lambda-veri 0.0 --lambda-sp 10.0 --smooth-label \
	--netE-pretrain /path/of/model_best.pth.tar

注意 我们会使用visdom模块 我们在训练的时候另外打开一个页面 
输入命令：
python -m visdom.server -port=6006 这个可视化就完成了

另外要下载他们第二阶段的模型

第三、整体全部精细处理

训练的命令
python train.py --display-port 6006 --display-id 1 \
	--stage 2 -d market1501 --name /directory/name/of/saving/checkpoints/ \
	--pose-aug gauss -b 256 -j 4 --niter 25 --niter-decay 25 --lr 0.0001 --save-step 10 --eval-step 5 \
	--lambda-recon 100.0 --lambda-veri 10.0 --lambda-sp 10.0 --smooth-label \
	--netE-pretrain /path/of/100_net_E.pth --netG-pretrain /path/of/100_net_G.pth \
	--netDi-pretrain /path/of/100_net_Di.pth --netDp-pretrain /path/of/100_net_Dp.pth

模型是训练最好的效果。


总结：
整个项目从开始到完成面临了很多问题
1、数据集和模型的下载
2、程序的微调（主要是路径的问题）
3、电脑的配置问题
4、时间太长
5、感觉不知道如何改进








