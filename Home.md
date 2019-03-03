# 欢迎来到 Web2Note 的 wiki页面!

### 快速使用指南
* python>=3.5
* 然后下列包都可以pip安装：
* PyQt5==5.12 (注意PyQtWebEngine可能需要单独安装，`pip install PyQtWebEngine`)
* pyqtgraph==0.10.0
* lxml==4.3.1
* beautifulsoup4==4.7.1
* jieba==0.39
* wordcloud==1.5.0
* Send2Trash==1.5.0
* pandas==0.24.1
* numpy==1.16.2
* scipy==1.2.1
* matplotlib==3.0.3
* python_speech_features==0.6
* librosa==0.6.3
* dtw==1.3.3

[以上内容通过`pipreqs ./ --encoding='utf8'`得到]

刚开始选择进入界面选择好路径，然后点击左上角“重载”-》“重载所有的笔记” 然后就可以了。

![MainWin1](https://github.com/highwindmx/Web2Note/blob/master/wiki/Snipaste_2019-02-16_21-46-13.png)

![MainWin2](https://github.com/highwindmx/Web2Note/blob/master/wiki/Snipaste_2019-02-20_20-11-05.png)

![AudioINOUT](https://github.com/highwindmx/Web2Note/blob/master/wiki/Snipaste_2019-03-03_22-59-57.png)


### 随便说说
自从Wiznote的Firefox插件凉凉以后就一直很难受，不过自从有大大介绍了[SingleFile](https://meta.appinn.com/t/topic/6494/38)以后，世界仿佛又友好了一些。所以这个项目也可以认为是一个Wiznote Alternative

不过摘录是可以了，怎么接下来收集管理就要靠自己了。

还好PyQt（本来是想用Flask或者Dash+summernote做的，不过还是偷懒了）是个很好的工具，过年闲下来就拿来练练手。

里面涉及了不少的PyQt各种模块Widget的使用方式，尤其是WebEngine这个香饽饽。

另外对于数据库没有用Sql，而是讨了个巧用Pandas加Json的方式，也算是土法上阵，用着感觉还不错。

每个笔记没有打包zip，原因是。。。python的zip没有一个好的remove的方法╮(╯▽╰)╭。

对于解析网页那块，主要网摘的是微信倒过来文章，各位如果有想魔改的随便整module/db.py下的parse函数就行。

关于语音识别分析那个吧，也就因为老婆说可以做个玩玩，用来分辨是家里那只猫咪在外面骚叫，就简单用了MFCC+DTW的算法，录音+保存后逐一比较识别。


