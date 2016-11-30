### 1.1 从csv文件中读取数据

你可以用read_csv 从csv文件中读取数据，默认以逗号作为分隔符。

我们使用一部分Montréal的骑行数据。这个[原始](http://donnees.ville.montreal.qc.ca/dataset/velos-comptage)页面，已经包含在这个库里了。我们使用的是2012以来的数据。

这个数据集是一列每天在Montréal的7条不同的自行车道上有多少人。

    broken_df = pd.read_csv('../data/bikes.csv')
    # Look at the first 3 rows
    broken_df[:3]



Date;Berri 1;Br�beuf (donn�es non disponibles);C�te-Sainte-Catherine;Maisonneuve 1;Maisonneuve 2;du Parc;Pierre-Dupuy;Rachel1;St-Urbain (donn�es non disponibles)

0	01/01/2012;35;;0;38;51;26;10;16;

1	02/01/2012;83;;1;68;153;53;6;43;

2	03/01/2012;135;;2;104;248;89;3;58;

你会发现数据被完全断开了，read_csv中有很多选项让我们去修正这个问题，我们可以:

.更改列分隔符为 ;

.将编码设置为 'latin1'(默认是'utf8')

.只解析'Date' 列

.设置日期有限而非月份有限

.在'Date' 上加索引

    fixed_df = pd.read_csv('../data/bikes.csv', sep=';', encoding='latin1', parse_dates=['Date'], dayfirst=True, index_col='Date')
    fixed_df[:3]    


### 1.2 查询某一列

当你读取cvs的时候，你得到了一个叫DataFrame(数据集)的对象,由行和列组成。从数据集中获取列跟从字典列获取元素的原理一样。以下是例子：

    fixed_df['Berri 1']
    
    Out[10]: 
    Date
    2012-01-01      35
    2012-01-02      83
    2012-01-03     135
    2012-01-04     144
    2012-01-05     197
    2012-01-06     146
    ……
    2012-11-02    1582
    2012-11-03     844
    2012-11-04     966
    2012-11-05    2247
    Name: Berri 1, dtype: int64

### 1.3 绘制数据列

只需要在后面加 .plot()，没有比这更简单的了。（注:实际上这样是不能绘图的，绘图需要导入matplotlib.pyplot 并且调用show函数）

显而易见的，很少人会在1、2、3月份骑行。

    fixed_df['Berri 1'].plot()
    import matplotlib.pyplot as plt
    plt.show()


我们也可以把所有的列绘制出来，这样显得有点大。可以看到如果所有列在一起是压扁的，但是所有的骑行的路径的基本相似--不适合骑行的天气，在哪里都一样。

    fixed_df.plot(figsize=(15, 10))
    plt.show()

### 1.4 把所有的操作放到一起

下面就是我们绘制图形需要的代码，放在一条里。

    df = pd.read_csv('../data/bikes.csv', sep=';', encoding='latin1', parse_dates=['Date'], dayfirst=True, index_col='Date')
    df['Berri 1'].plot()
    plt.show()

