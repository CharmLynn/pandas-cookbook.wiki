我们将使用新的数据集，来演示怎么处理更大的数据集。这个是[NYC OPEN DATA](https://nycopendata.socrata.com/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9) 311服务的一个子集。


    complaints = pd.read_csv('../data/311-service-requests.csv')


### 2.1 这里面到底有什么（概要）

当你查看一个大的数据集，不是显示全部内容，而是给你显示概要。这包含了所有所有列，以及每列里有多少非空值。

    complaints
--------------------------

    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 111069 entries, 0 to 111068
    Data columns (total 52 columns):
    Unique Key                        111069  non-null values
    Created Date                      111069  non-null values
    Closed Date                       60270  non-null values
    Agency                            111069  non-null values
    Agency Name                       111069  non-null values
    ……
    dtypes: float64(5), int64(1), object(46)

### 2.2 查找行和列

查找某一列，可以直接把列明当作索引

    complaints['Complaint Type']
------------------------------

    0      Noise - Street/Sidewalk
    1              Illegal Parking
    2           Noise - Commercial
    3              Noise - Vehicle
    4                       Rodent
    5           Noise - Commercial
    ...
    111065            Illegal Parking
    111066    Noise - Street/Sidewalk
    111067         Noise - Commercial
    111068           Blocked Driveway
    Name: Complaint Type, Length: 111069, dtype: object

如果想得到前5行，我们可以用切片：df[:5]
这是一个很有效的方式感官上查看下数据集里存的是何种信心——花一分钟去看一下内容，感知这个数据集

    complaints[:5]
    内容省略