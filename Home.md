# 这里是PYCLT的使用说明
# 将教会您如何使用PYCLT

## pyclt需要什么样的环境?
* 完整的python3环境
* 正常工作的python3 pip包管理器
* 正常的网络环境

## 如何安装pyclt?
###### 1.配置python3环境
###### 2.使用pip包安装pyclt,以下的命令仅供参考,具体根据电脑中的python环境进行改变
* Windows : `pip install pyclt`
* Linux   : `sudo pip3 install pyclt`
* Linux   : `sudo pip install pyclt`
###### 您也可以将代码克隆到电脑并使用`python3 setup.py install`来进行安装
## 如何使用pyclt?

`clt* [command or text]`
* "*"星号代表使用的翻译api,n为网易,b为百度,j为金山
#### 命令列表:
*    -help       显示这个菜单
*    -donate     打开捐赠网页
*    -about      显示相关信息
*    任何文本    翻译这段文字并且显示在命令行
*    无参数      启动GUI版本的PYCLT
    
    
### 命令示例
* `cltj get`
       
使用网易有道翻译api,翻译get这个词,并显示结果在命令行

* `cltn "what the fuck"` 

使用金山翻译api,翻译what the fuck这个语句并显示结果在命令(注意重点,翻译有空格的文本时,请套上引号或双引号)

* `cltn` 

无参数,启动GUI程序

## 注意
* 翻译有空格的文本,需要套上引号,如`cltn "get jinx"`
* 未完待续...

