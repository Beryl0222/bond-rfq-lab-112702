# 数据契约

报价cleanPrice是每100元面额的分数价格，face也是分；每笔最小面额100000分。应计利息为票面年息按ACT/365累计至交收日，不含交收日；12月1日为付息日，当日交收不再附带本期票息。统一平均价按实际成交数量加权，只能在同一交收日组内平均。默认分配政策为先满足全量约束再按确认顺序分配部分约束，客户可选按请求数量同比例分配，但不能改变已告知政策；尾数按确认顺序整最小面额分配。每客户的费用分摊尾差按客户ID顺序补分，合计等于真实费用。不同交易商报价的数量不可混作一个原子成交承诺。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- dealer_quote：cleanPrice, dealer, expires, face, id, settleDate。
- client_confirm：request。
- dealer_fill：face, quote, trade。
- client_cancel：face, request。
- delivery：face, trade。
- trade_correction：cleanPrice, trade。
- cash_confirm：amount, client。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。
