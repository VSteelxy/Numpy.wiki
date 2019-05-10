# Numpy数据结构(内存结构)  
    下面让我们来看看ndarray数组对象是如何在内存中储存的。 
 
![内存结构图](https://images2015.cnblogs.com/blog/755739/201511/755739-20151108011819633-1403645817.jpg)   

- `dtype` 对象则知道如何将元素的二进制数据转换为可用的值。如上图每32位表示一个有用数据  
- `dim count` 表示数组维数，上图为2维数组  
- `dimmension` 3×3给出数组的`shape`  
- `strides` 中保存的是当每个轴的下标增加1时，数据存储区中的指针所增加的字节数。例如图中的strides为12,4，即第0轴的下标增加1时，数据的地址增加12个字节：即a[1,0]的地址比a[0,0]的地址要高12个字节，正好是3个单精度浮点数的总字节数；第1轴下标增加1时，数据的地址增加4个字节，正好是单精度浮点数的字节数。  

以上摘自《用Python做科学计算》，版权归原作者所有。
***  
    下面我们就来思考如果我们来创造数据结构需要什么  

![](https://ask.qcloudimg.com/http-save/yehe-1731059/qvdsl0i35j.png?imageView2/2/w/1620)  

1. 首先我们知道，存放东西(数据)我们需要盒子来装对吧，那什么样的盒子合适呢？这就要看我们的数据的大小了，所以我们需要数据的类型`dtype`  
2. 然后，内存中是没有跨度的，如何表示高维数的结构呢？这时候就要我们定义跨度`strides`。这样我们就能通过跨度中的字节数大小方便的移动指针；
一维数组的时候很简单，直接移动数据类型的大小；二维的时候就需要先确定是哪一行的，这时候跨度中的右起第二个数就是一个维度的总字节数，这样寻址就很快了
3. 后面要解释的是给出数组的`shape`，这个就直接确定了`strides`里面的数据了(这个属性我们是可以手动操作的，后面会详细介绍)
4. 最后，当然需要一个指针咯  
***  
下面摘自[菜鸟教程](https://www.runoob.com/numpy/numpy-ndarray-object.html)
>创建一个 ndarray 只需调用 NumPy 的 array 函数即可： 
>>## numpy.array(object, dtype = None, copy = True, order = None, subok = False, ndmin = 0)  

<table class="reference">
<thead>
<tr>
<th style="text-align:left">名称</th>
<th style="text-align:left">描述</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left">object</td>
<td style="text-align:left">数组或嵌套的数列</td>
</tr>
<tr>
<td style="text-align:left">dtype</td>
<td style="text-align:left">数组元素的数据类型，可选</td>
</tr>
<tr>
<td style="text-align:left">copy</td>
<td style="text-align:left">对象是否需要复制，可选</td>
</tr>
<tr>
<td style="text-align:left">order</td>
<td style="text-align:left">创建数组的样式，C为行方向，F为列方向，A为任意方向（默认）</td>
</tr>
<tr>
<td style="text-align:left">subok</td>
<td style="text-align:left">默认返回一个与基类类型一致的数组</td>
</tr>
<tr>
<td style="text-align:left">ndmin</td>
<td style="text-align:left">指定生成数组的最小维度</td>
</tr>
</tbody>
</table> 
 
    接下来就创建一个ndarray  

>首先是安装numpy包，`cmd`命令行模式下`pip install numpy`
>>import numpy as np  
>>a = np.array([1,2,3])  
>>print (a)  
>>>输出结果如下：  
>>>[1, 2, 3]  

    上面的是一维的数组，我们来创建二维的数组

>多于一个维度    
>>import numpy as np  
>>a = np.array(\[\[1,  2\],  \[3,  4\\]\\])(这里存在转义问题，我没有解决。。后面的两个斜杠\是多余的)  
>>print (a)  
>>>输出  
>>>  [[1, 2]   
>>>[3, 4]]  

    大家发现，输出的结果是不是像矩阵，这样一来就和`MATLAB`的形式差不多了，方便进行数据操作  
### 这样一来，我们就能创建我们想要的高维数组了，细心的你会发现，那如果是那种数据量大的，维数高的数组，像上面那样手敲的还得要注意格式，敲完数据就可以下班了对吧，哈哈哈，后面我们就要学习相关的属性来快速操作ndarry