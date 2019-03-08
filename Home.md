# 范围

***

147服务器 ：

### payCenter
     1. 支付相关
     2. 绑定会员卡
     3.开通会员卡
### ticketCenter
     1.订单相关

###  confirmOrderProcessTask
     1.订单出票


***


65服务器 ：
### payCenter
     1. 会员支付相关


# 规则

## 电影卡规则
###  峰鸟卡规则

    2D用一张电影卡票价不能超过50元，   
    3D用两张电影卡票价不能超过90元，  
     IMAX用三张电影卡票价不能超过135元

> select p.film_format as '影片属性(1.2D;2.IMAX_2D;3.3D;4.IMAX_3D;)',p.max_price ,p.vouchers_scope_id ,s.vouchers_scope_name  from  pay_vouchers_scope_max_price p ,pay_vouchers_scope s where p.vouchers_scope_id='1' and s.vouchers_scope_id=p.vouchers_scope_id


## 其它规则

###  支付相关
    1. 券支付时，在出票成功前属于冻结状态，出票失败则自动释放券返回用户
    2. 电影卡支付，在支付成功时即扣除次数

###  退款相关

    1. 针对券退款 ，直接于后台中点击 退款 【退钱不退券】
    2. 针对电影卡，退款前，需将订单修改为出票成功 点击退款 ，会将卡与钱都会退至用户
    3. 针对会员卡退款，后台仅作标记退票，不处理退款流程，需用户找影院前台退款
    4. 会员卡退款，手续费是不退的（资金在于影城）


#  遇到的问题


## 支付

#### 

[开通会员卡失败](https://github.com/fxlysm/querstion/wiki/%E5%BC%80%E9%80%9A%E4%BC%9A%E5%91%98%E5%8D%A1%E6%8F%90%E7%A4%BA%E2%80%9C%E6%B8%A0%E9%81%93%E6%9D%83%E9%99%90%E4%B8%8D%E8%B6%B3%E2%80%9D) 


## 订单


## 会员卡相关

[绑定电影卡](https://github.com/fxlysm/querstion/wiki/%E6%9F%A5%E8%AF%A2%E4%BC%9A%E5%91%98%E5%8D%A1%EF%BC%88%E7%BB%91%E5%8D%A1%EF%BC%89)

[影院暂未开通渠道会员卡功能](https://github.com/fxlysm/querstion/wiki/%E5%8F%8D%E9%A6%88%E7%BA%BF%E4%B8%8A%E7%BB%91%E5%AE%9A%E5%90%8E%E6%97%A0%E6%B3%95%E8%AF%BB%E5%8F%96%E5%88%B0%E4%BC%9A%E5%91%98%E4%BB%B7)




## 其它异常
[无法加载出热映数据](https://github.com/fxlysm/querstion/wiki/%E9%A6%96%E9%A1%B5%E6%97%A0%E6%B3%95%E5%8A%A0%E8%BD%BD%E7%83%AD%E6%98%A0%E6%95%B0%E6%8D%AE)