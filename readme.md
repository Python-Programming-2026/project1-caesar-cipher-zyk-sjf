# python编程作业-凯撒密码

__组员信息__
姓名：  张益恺  
姓名：  宋济甫

分工：张益恺：代码实现，资料查询
      宋济甫：完成md文档及视频制作

__工作原理__：
将字母表中的每一个字母，按照固定的位数循环移动，进行加密，固定的位数为偏移量

__代码展示__：

```python
import string
def generate_key(shift):                 #shift为偏移量，即密码偏移的距离
    letters = string.ascii_letters[26:]  #切片，只取后二十六位大写字母
    key = {}                             #创建字典，需要字典中键值对一一对应的功能进行明文的加密
    for index,c in enumerate(letters):   #取出索引与值进行对应加密
        key[c] = letters[(index + shift) % len(letters)]
    return key                           #返回密码本

def encryption(key,message):
    cipher = ''                          #创建密文，其类型为字符串
    for c in message:                    #循环加密
        cipher += key[c]                 
    return cipher                        #返回密文

if __name__=='__main__':                 #主程序入口
    message = input("请输入要加密的内容:")
    shift = int(input("请输入偏移量:"))
    key = generate_key(shift)
    cipher = encryption(key,message)
    print(cipher)
```

__程序演示视频__

<video src="demo.mp4" controls width="600"></video>



__用到的知识__
列表的遍历、切片，循环结构，用户键盘录入
函数的定义及调用，导入库函数
