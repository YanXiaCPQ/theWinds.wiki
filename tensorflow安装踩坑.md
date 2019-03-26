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

双显卡只有一张在跑
单靠这个是不行的 os.environ["CUDA_VISIBLE_DEVICES"] = "1,2"    
解决：  
from keras.models import Model  
from keras.utils import multi_gpu_model  
model = Model(inputs=inputs, outputs=output)  
parallel_model = multi_gpu_model(model, gpus=2)  
parallel_model.compile(  
        loss='binary_crossentropy',  
        optimizer='adam',  
        metrics=[binary_accuracy])  

