DCGAN是一个生成图片的

首先下载数据集
命令如下
$ python download.py mnist celebA
也可以使用自己的数据集 目前训练的就是一个动漫头像的数据集

其次就是训练
$ python main.py --dataset mnist --input_height=28 --output_height=28
$ python main.py --dataset celebA --input_height=108 --crop

如果是自己的数据集
$ python main.py --dataset=eyes --input_fname_pattern="*_cropped.png" --train

然后就是测试
$ python main.py --dataset mnist --input_height=28 --output_height=28
$ python main.py --dataset celebA --input_height=108 --crop

自己的数据集同理测试
$ python main.py --dataset=eyes --input_fname_pattern="*_cropped.png" 

总结：
目前正在训练阶段 后续工作 代码的认知以及其他的后续上传心得