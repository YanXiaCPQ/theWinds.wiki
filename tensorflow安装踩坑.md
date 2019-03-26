https://tensorflow.google.cn/install/source_windows

https://tensorflow.google.cn/install/gpu

https://developer.nvidia.com/cuda-gpus

https://zhuanlan.zhihu.com/p/37086409

CUDA 9.0

https://developer.nvidia.com/cudnn


报错信息
Error : Failed to get convolution algorithm. This is probably because cuDNN failed to initialize, so try looking to see if a warning log message was printed above.
import tensorflow as tf
config = tf.ConfigProto（）
config.gpu_options.allow_growth = True 
sess = tf.Session（config = config）