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

也可以把这两个内容合并，并且与位置无关

    complaints['Complaint Type'][:5]
    complaints[:5]['Complaint Type']


### 2.3 设置多列

如果我们仅仅想知道complaint type 和 the borough 而不关注其他信息，pandas对选择数据集列的子集非常容易，只要检索需要的列即可。


    complaints[['Complaint Type', 'Borough']]
-------------

                       Complaint Type          Borough
    0         Noise - Street/Sidewalk         QUEENS
    1                 Illegal Parking         QUEENS
    2              Noise - Commercial      MANHATTAN
    3                 Noise - Vehicle      MANHATTAN
    4                          Rodent      MANHATTAN
    ...
    85552    Traffic Signal Condition       BROOKLYN
    85553            Derelict Vehicle       BROOKLYN
    85554                Construction         QUEENS
    85555  For Hire Vehicle Complaint      MANHATTAN
    
    [85556 rows x 2 columns]


2.4 查找最常见的“complaint type” （反馈类型）

这绝对是非常简单的问题，只要用.value_count函数即可完成

    complaints['Complaint Type'].value_counts()
--------------------------------------------------
    HEATING                                 13409
    GENERAL CONSTRUCTION                     5642
    Street Light Condition                   5320
    PLUMBING                                 4110
    DOF Literature Request                   3952
    PAINT - PLASTER                          3885
    Blocked Driveway                         3458
    NONCONST                                 2981
    Street Condition                         2501
    ....
    Invitation                                  1
    Tunnel Condition                            1
    Poison Ivy                                  1
    Snow                                        1
    DFTA Literature Request                     1
    Trans Fat                                   1
    Municipal Parking Facility                  1
    DHS Income Savings Requirement              1
    DWD                                         1
    Name: Complaint Type, dtype: int64

如果查看top10 

    complaints['Complaint Type'].value_counts()[:10]
    结果省略

为了达到最好的结果，我们可以plot
   
    complaints['Complaint Type'].value_counts()[:10].plot(kind='bar')


    