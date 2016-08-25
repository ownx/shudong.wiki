```
id 默认自增id
order_sn 订单号 唯一  订单号：act + 年月日时分秒 + 3位随机数字
openid 微信id
user_name 用户昵称
mobile 用户手机号
user_id 用户id
type 订单类型 活动act 会员vip
activity_id 活动id
activity_title 用户标题
detail 订单说明 活动名字 
answer_id 报名id
order_price 支付金额
discount 折扣 默认为100 
pay_time 支付时间
refund_time 退款时间
created_time 订单创建时间
refund_price 此订单退款总金额 有可能多次退款
pay_price 此订单支付总金额 有可能多次支付
status 默认0 订单正常 1支付超时 1.已到账 2已支付 3未支付成功 4申请退款 5退款中 6.已退款 7发起人结算中 8发起人已结算
```