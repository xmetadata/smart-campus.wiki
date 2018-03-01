# 功能主体：
学校，家长
# 功能表：
* PaymentType
* Payment
# 功能表结构：
* PaymentType
 * id pay_name amount during
* Payment
 * id payment_type start_time end_time student_id confirm_time status remarks
# 字段功能详解：
* PaymentType
 * id：vip类型关联主键
   pay_name：vip描述，为前台直接显示，如 季度会员，价值￥30/month
   amount：金额
   during：该vip会员有效时间
* Payment
 * id：vip记录关联主键
   payment_type：vip类型主键
   start_time：vip开始时间
   end_time：vip结束时间
   student_id：绑定学生关联主键，用于将缴费信息与学生绑定，多人缴费只需一个会员
   confirm_time：vip办理确认时间
   status：此vip办理结果，因缴费方式及验证方式不同用于统一管理
   remarks：备注
# VIP功能逻辑：
Objects:
* 家长：
   VIP缴费：
      微信充值
      门户充值
   充值结果反馈
* 学校：
   校园卡缴费确认
   接收校园卡充值反馈
   