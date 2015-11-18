#宠托邦 need API
	1. uid token 一类的参照 铃铛，爱宠团
	2. 性别一类 统一 0男 其他女  or（铃铛是 1男 其他女）
	
## 登录 注册 common
	和 铃铛，爱宠团 一样	
	
## 通用二级字段
#### 图片列表字段
+ 请求链接: ImageItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id| string | 图片id |
image | string | 图片地址 |
	
#### 宠物字段
+ 请求链接: PetItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 宠物id |
name | string | 宠物名 |
gender | int | 性别 | 0:公,1:母 |
avatar | string | 宠物头像 | 
breed | string | 犬种 | 比熊
category | String | 宠物犬型 | 中型犬
birthday | string | 宠物生日时间 | 时间戳
body_shape | int | 宠物的体型 | 1:小型犬,2:中型犬,3:大型犬,4:猫,5:小宠

#### 用户信息
+ 请求链接: UserItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 用户id |
nickname | string | 用户昵称|
gender | int | 性别 | 0:公,1:母 |
avatar | string | 头像 | 
phone | string | 用户电话 | 
is_master | int | 是否为寄养师 | 1是寄养师，0不是


## 首页
	获取首页列表配置数据。大致为4种类型
	1. 地点推荐（id，地点名字，图片，地点推荐文案）
	2. 成为寄养师（名字，文案，图片）
	3. 单店推荐＝ 2.寄养服务列表页 
	4. 专题活动（id，活动标题，图片，活动简介，活动url）

### [100]首页配置 待定
+ 请求链接: /homepage
+ 请求方式: POST
+ 请求说明:  
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功,11112:没更多数据加载
message | string | 返回的提示信息

+ 返回数据 (array)

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |


### [101]寄养服务列表页
+ 请求链接: /masterlist
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20
pro_id | int | 省id |
city_id | int | 城市id |
address| string | 我的地点 |
heat| int | 热度 | 评论数高低,1:由高到低,0:由低到高(单排序)
price | int | 价钱 | 价钱高低,1:由高到低,0:由低到高(单排序)

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功,11112:没更多数据加载
message | string | 返回的提示信息

+ 返回数据 (array)

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | int | 寄养师id |
family_name | string | 寄养师别名 |
slogan | string | 寄养服务口号 | 仅一行显示，多出...
address | string | 寄养师地址 | 海淀
lowest_price | int | 寄养最低价格 | 
category | string | 寄养类型 | 幼小中大 猫 小宠
comment_nums | int | 评价总数 |
avatar | string | 寄养师头像 |
imgs | array:ImageItem | 背景大图列表 | string数组
is_collect | int | 是否收藏过 | 1是收藏过，0是未收藏

### [102]寄养服务详情页
+ 请求链接: /master
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id | int | 寄养师id | 

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功,10001:失败
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
title | string | 标题 | 待议，如果能拼接出来就不需要返回
imgs | array:ImageItem | 背景大图列表 | string数组，1期 至少2张
nickname | string | 寄养师昵称 | 微信端是有真实名字和别名两种。app端显示只显示昵称
lowest_price | string | 寄养最低价格 | 
slogan | string | 寄养服务口号 | 仅一行显示，多出...
avatar | string | 寄养师头像 |
gender | int | 性别| 0:男,1:女|
register_time | string | 注册时间 | 时间戳
comment_nums | int | 评价总数 |
comment | obj:CommentItem | 评论相关 |
pro_id|int|省id|
city_id|int|城市id|
address | string | 详细地址 | 
postcode | string | 邮编 |
lat | string | 经度 | 用于打开地图页查看用
lon | string | 纬度 |
address_img | string | 地址图片 | 
type|int|寄养师类型|0:家庭寄养,1:宠物店寄养。目前没用，预留
category|array:CategoryItem |宠物分类| 列表
feature | array:FeatureItem | 服务特色 | 一个列表
intro|string|寄养师介绍|
phone|string|联系方式| 预留
is_collect | int | 是否收藏过 | 1是收藏过，0是未收藏

#### 评论item
+ 请求链接: CommentItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
star|int|评论星级|1-5 星级评价
content|string|评论内容|
created|date|评论时间|
uid|string|评论的用户id|
name|string|用户名|
avatar|string|用户头像|

#### 寄养设置宠物分类
+ 请求链接: CategoryItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
cate_id | string | 类型id |
category_name | string | 类型名称 | 小型犬。左边的值
price | string | 类型价格 | 30元/天 右边的值

#### 寄养设置特色服务
+ 请求链接: FeatureItem
+ 请求方式: inner
+ 返回结果
+ 返回数据 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
cate_id | string | 类型id |
category_name | string | 类型名称 | 小型犬。左边的值
is_check | int | 是否选中 | 1是选中，0是未选
img | string | 显示的图片 | 有则有，没有为空

### [103]评论列表接口
+ 请求链接: /commentlist
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id|int|寄养师id|必填
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功,11112:没更多数据加载
message | string | 返回的提示信息

+ 返回数据 (array) extends: Comment

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [104]标配服务
+ 请求链接: /standerd-service
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id|int|寄养师id|必填

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 (array) extends: CategoryItem

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [105]寄养师时间表
+ 请求链接: /schedule
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id|int|寄养师id|必填

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 (array) 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
disable_day | string | 不可点击的日期列表 | 格式待定。最好是 时间戳


### [106] 宠物列表
+ 请求链接: /petlist
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id | int | 宠物主人id | 必填。可以是我自己，也可以是别人的

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 (array) 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 宠物id |
name | string | 宠物名 |
gender | int | 性别 | 0:公,1:母 |
image | string | 宠物头像 | 
breed | string | 犬种 | 比熊
category | String | 宠物犬型 | 中型犬
birthday | string | 宠物生日时间 | 时间戳

### [107] 新增，编辑宠物
+ 请求链接: /updatepet
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 宠物id | 新增是0 。编辑是服务器返回的值
name | string | 宠物名 |
gender | int | 性别 | 0:公,1:母 |
image | string | 宠物头像 | 
breed | string | 犬种 | 比熊
category | String | 宠物犬型 | 中型犬
birthday | string | 宠物生日时间 | 时间戳

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 (array) 

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 宠物id |

### [108] 删除宠物
+ 请求链接: /deletepet
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
pet_id | string | 宠物id | 要删除的宠物id

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 

### [109] 获取用户信息
+ 请求链接: /userinfo
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id | int | 用户id |必填

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 extends: UserItem

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [110] 下订单
+ 请求链接: /reservation
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id | int | 寄养师id |必填
pets | string | 宠物id | 多个宠物id逗号分割 1,2,3
start_time | string | 寄养开始时间(当天开始00:00:00)| 时间格式待定
end_time | string | 寄养终止时间(当天结束23:59:59)|
comments | string | 留言备注 | 

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |

### [111] 订单付款
+ 请求链接: /pay
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
pay_method | string | 支付方式 | alipaydirect:支付宝;wxpay:微信

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

### [112] 订单列表
+ 请求链接: /userorders
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20
type | int | 寄养师id |必填


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功 
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
status|int|订单状态|status:0,待付款;1,待寄养,寄养中,2:交易成功(待评价),3:交易完成,4:已取消,9:处理中,10:处理完成| 订单状态最好也参照爱宠团。请求是一套统一的。返回是一套统一的
status_msg | string | 订单状态描述 | 取这个值直接显示
time_over|int|0:没结束,1:已经结束| 待定，不清楚字段含义。
master_name | string | 寄养师名字 |
pet_img | string | 宠物图片 |
pet_name | string | 宠物名字 |
pet_breed | string | 宠物类型 |
unit_price|int|订单单价 |
days | int | 天数 |
start_time|date|寄养开始时间 |
end_time|date|寄养结束时间 |
price | int | 订单价格 | 总价格
contact | string | 联系电话 | 预留
created | string | 订单创建时间 | 时间戳

### [113] 订单详情
+ 请求链接: /order-detail
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
status|int|订单状态|status:0,待付款;1,待寄养,寄养中,2:交易成功(待评价),3:交易完成,4:已取消,9:处理中,10:处理完成| 订单状态最好也参照爱宠团。请求是一套统一的。返回是一套统一的
status_msg | string | 订单状态描述 | 取这个值直接显示
family_image | string | 寄养师图片 |
family_name | string | 寄养师名称 | 预留，暂时用不上
family_slogan |string | 寄养师口号 |
pests | array:PetItem | 寄养的宠物列表 | 里面有宠物的类型
stander_service | array:CategoryItem | 标准服务列表 | 根据这个算价钱
pay_price | string | 订单总价 | 如果服务器返回的总价和app计算的不一样怎么办.以服务器为准
userinfo |obj:UserItem | 用户信息 |
start_time | string | 开始时间 |
end_time | string | 结束时间 |
cancel_reason | string | 订单取消原因 | 

### [114] 取消订单
+ 请求链接: /cancelorder
+ 请求方式: POST
+ 请求说明: 用户待付款
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
reason | string | 取消原因 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [115] 寄养主拒绝用户订单
+ 请求链接: /refuse
+ 请求方式: POST
+ 请求说明: 用户待付款
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
master_id | int | 寄养师id |
reason | string | 拒绝原因 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
master_id | string | 寄养师id |

### [116] 取消寄养
+ 请求链接: /cancelfoster
+ 请求方式: POST
+ 请求说明: 用户已付款，待寄养
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
reason | string | 拒绝原因 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |


### [117] 用户中止寄养
+ 请求链接: /stopfoster
+ 请求方式: POST
+ 请求说明: 用户已付款，寄养中
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |
reason | string | 拒绝原因 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [118] 用户确认完成寄养
+ 请求链接: /confirmpay
+ 请求方式: POST
+ 请求说明: 用户已付款，寄养中
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
order_id | string | 订单id |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |




## 爱宠状态
### [119] 爱宠状态列表
+ 请求链接: /petstatus
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
created | string | 时间 | 时间戳
avatar | string | 寄养师头像 | 
content | string | 寄养师写的内容 | 
imgs | array:ImageItem | 图片列表 | 

### [120] 爱宠状态顶部图片配置
+ 请求链接: /pet-top-pic
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
image | string | 图片地址 | 

## 消息
### [121] 最新的消息
+ 请求链接: /message-recent
+ 请求方式: POST
+ 请求说明: 待定
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 


### [122] 系统消息列表
+ 请求链接: /message-system
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
id | string | 信息id | 
content | string | 消息内容 |
created | string | 时间 |

### [123] 聊天消息列表
+ 请求链接: /message-system
+ 请求方式: POST
+ 请求说明: IM服务器给
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
id | string | 信息id | 
user | obj:UserItem | 用户信息 |
created | string | 时间 |
message | string | 最新的消息 |
unread_count | int | 未读消息数 |

## 我的
### [124] 上传图片接口
+ 请求链接: /upload
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
type | int | 类型 | 0:寄养师换图头图,1:宠物寄养状态照片,2:用户或宠物头像

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 array

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
id | string | 图片id | 用于做后续操作
image | string | 图片地址 |

### [125] 编辑用户信息
+ 请求链接: /user-edit
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 用户id |
nickname | string | 用户昵称|
gender | int | 性别 | 0:公,1:母 |
avatar | string | 头像 | 
phone | string | 用户电话 | 
email | string | 邮箱 | 
province | string | 省 | 
city | string | 市 | 
area | string | 区 | 
address | string | 详细地址 | 


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 array

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 

### [126] 收藏列表
+ 请求链接: /collect-list
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
page | int | 页数 | 起始1
count | int | 每页请求数量 | 默认20

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 array

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 
id | int | 寄养师id |
family_name | string | 寄养师别名 |
slogan | string | 寄养服务口号 | 仅一行显示，多出...
address | string | 寄养师地址 | 海淀
lowest_price | int | 寄养最低价格 | 
category | string | 寄养类型 | 幼小中大 猫 小宠
comment_nums | int | 评价总数 |
avatar | string | 寄养师头像 |
imgs | array:ImageItem | 背景大图列表 | string数组
is_collect | int | 是否收藏过 | 1是收藏过，0是未收藏

### [127] 添加，取消收藏
+ 请求链接: /collect
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 寄养师id | 
type | int | type:0(收藏), type:1(取消收藏) | 

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code | int | 10000 :成功
message | string | 返回的提示信息

+ 返回数据 array

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- | 


### [128]成为寄养师接口 待定
+ 请求链接: /become
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
realname | string | 用户真实姓名 |
gender|int|性别| 0:男,1:女 |
contact|string|用户联系方式|
pro_id|int|省id|
city_id|int|市id|
address|string|具体地址|
identity|string|身份证号|
type|int|寄养师类型|0:家庭寄养,1:宠物店


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
|code|int|10000 :成功,10001:失败,10400:你还添加用户信息||
|message|string|返回的提示信息||


+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
|master_id|int|寄养师ID|


### [129]成为寄养师接口 待定
+ 请求链接: /become
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
realname | string | 用户真实姓名 |
gender|int|性别| 0:男,1:女 |
contact|string|用户联系方式|
pro_id|int|省id|
city_id|int|市id|
address|string|具体地址|
identity|string|身份证号|
type|int|寄养师类型|0:家庭寄养,1:宠物店


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
|code|int|10000 :成功,10001:失败,10400:你还添加用户信息||
|message|string|返回的提示信息|


+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
|master_id|int|寄养师ID|


### [130] 获取寄养师发布服务信息
+ 请求链接: /master-service-get
+ 请求方式: POST
+ 请求说明: 返回的结果如果为空，就是缺少该步骤
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败|
message|string|返回的提示信息|


+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
imgs | array:ImageItem | 图片列表 |
intro | string | 服务摘要 | 这是口号吗？
prices | array:CategoryItem | 选择的宠物类别 |
standards | array:CategoryItem | 标准服务列表 |
features | array:CategoryItem | 特色服务列表 |
province | string | 省 | 
city | string | 市 | 
area | string | 区 | 
address | string | 详细地址 | 

### [131] 保存寄养师 服务摘要
+ 请求链接: /master-intro-edit
+ 请求方式: POST
+ 请求说明: 返回的结果如果为空，就是缺少该步骤
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
intro | string | 服务摘要 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败|
message|string|返回的提示信息|


+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [131] 保存寄养师 服务摘要
+ 请求链接: /master-intro-edit
+ 请求方式: POST
+ 请求说明: 返回的结果如果为空，就是缺少该步骤
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
intro | string | 服务摘要 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败|
message|string|返回的提示信息|


+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [132] 保存寄养师 设置服务
+ 请求链接: /master-standard-edit
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
standard | array:CategoryItem | 设置服务列表 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [133] 保存寄养师 价格设置
+ 请求链接: /master-prices-edit
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
prices | array:CategoryItem | 设置价格列表 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [134] 保存寄养师 特色服务
+ 请求链接: /master-features-edit
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
features | array:CategoryItem | 设置特色列表 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [135] 保存寄养师 地址
+ 请求链接: /master-address-edit
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
province | string | 省 | 
city | string | 市 | 
area | string | 区 | 
address | string | 详细地址 |

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [136] 发布寄养服务
+ 请求链接: /become
+ 请求方式: POST
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | string | 寄养师id |
imgs | array:ImageItem | 图片列表 |
intro | string | 服务摘要 | 这是口号吗？
prices | array:CategoryItem | 选择的宠物类别 |
standards | array:CategoryItem | 标准服务列表 |
features | array:CategoryItem | 特色服务列表 |
province | string | 省 | 
city | string | 市 | 
area | string | 区 | 
address | string | 详细地址 | 

+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [137] 寄养师设置禁止寄养时间信息
+ 请求链接: /setday
+ 请求方式:
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
master_id | array:String | 寄养师id |
forbid | array:String | 禁止寄养的时间 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |

### [138] 寄养师添加支付宝账户
+ 请求链接: /createaccount
+ 请求方式:
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
number | string | 支付宝账号 |
username | string | 用户名 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
id | string | 账户id |

### [139] 显示账户总钱数
+ 请求链接: /income
+ 请求方式:
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
total | string | 钱数 |

### [140] 寄养师发布照片
+ 请求链接: /pet-status-publish
+ 请求方式:
+ 请求说明: 
+ 请求参数:

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- 
imgs | array:String | 图片列表的id |
content | string | 编辑的内容 |


+ 返回结果

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |
code|int|10000 :成功,10001:失败,10400:你还添加用户信息|
message|string|返回的提示信息|

+ 返回数据

名字 | 类型 | 注释 | 备注
--- | --- | --- | --- |



	