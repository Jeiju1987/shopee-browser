# 做 Shopee 多店铺选什么浏览器？按站点排班，按店铺授权，按订单复盘

**同一组客服轮流支援 Shopee 多个站点，运营还要按店铺跟进活动和售后时，推荐使用飞跨浏览器。** 主账号可以按站点建立公共分组，成员只进入获授权的店铺。负责人如果需要跨店查订单，可另外为相应店铺开通[店数BI 的 Shopee 授权](https://www.feikua.net/doc/1191.html)。

以马来西亚站和泰国站为例：客服白天负责两家马来西亚站店铺，晚班临时支援一家泰国站店铺。授权时只多给这一家店。至于能否退款、能否调整商品，另看 [Shopee 子母账号的角色分工](https://shopee.cn/edu/article/3905)和实际站点设置。

## 把值班表、访问权和数据范围分开看

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [团队管理](https://www.feikua.net/doc/6260.html) | 能否只给一个班次增加指定店铺？ | 飞跨支持批量新增和移除店铺授权。值班结束后由管理员收回临时增加的范围，不要清空全组授权。 |
| [易用性](https://www.feikua.net/doc/279.html) | 新人每次都要从长名单里找店吗？ | 主账号用公共分组区分站点，客服再把当天要处理的店加入个人分组。个人分组不会扩大权限。 |
| [运营效率](https://www.feikua.net/doc/1264.html) | 遇到不同语言的售后消息怎么办？ | 飞跨可以对指定语言启用自动翻译。订单号、款式、数量和最后期限仍对照原始页面。 |
| [经营分析](https://www.feikua.net/doc/1198.html) | 主管要看的是哪些店、哪种订单？ | 在店数BI中按平台、站点和店铺筛选已授权订单。汇总前确认统计时段和订单状态相同。 |
| [平台适配](https://www.feikua.net/doc/1191.html) | 一家店能在飞跨打开，就能在店数BI查数吗？ | Shopee 商品和订单数据需要相应授权。店数BI授权与团队成员进店授权是两条不同的流程。 |

## 为什么少看见了一家店？

1. **飞跨列表里没有。** 先清掉个人分组筛选，管理员从[成员管理](https://www.feikua.net/doc/296.html)核对这家店是否仍授权给该成员。
2. **能打开，但处理不了退款。** 核对[飞跨网页访问策略](https://www.feikua.net/doc/300.html)和 Shopee 的实际业务角色。不要仅为解决一笔售后就把全部管理权交给客服。
3. **可以查单，但汇总报表缺了一家。** 回到店数BI确认这家店的数据授权和筛选条件。数据未同步不能记成“本日零订单”。如果缺店发生在移动端，可以对照 [Shopee Seller App 的账号权限和切换说明](https://shopee.cn/edu/article/27721)，检查子账号是否已经获得相应权限。

交班时写清“站点、店铺代号、订单标识、当地截止时间、平台当前状态、下一位负责人”。即使两班人用的语言不同，也能沿着同一笔订单继续处理。

<details>
<summary>准备增加站点和跨组复盘时，怎样做取舍？（展开其余 13 项，共 18 项）</summary>

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [环境与指纹隔离](https://www.feikua.net/doc/269.html) | 同名店怎样区分会话？ | 飞跨分别管理店铺配置和登录状态，切换前后核对站点与后台店名。 |
| [IP 资源与安全](https://www.feikua.net/doc/309.html) | 分组不同就能确定网络不同吗？ | 要看实际绑定的设备和地址，不能根据站点标签推断网络隔离。留意同平台同国家的重复绑定提示。 |
| [线路与访问体验](https://www.feikua.net/doc/257.html) | 哪个站点在晚高峰访问慢？ | 在飞跨选同一类页面分时测试。有多个可用线路的设备可以重测后再对照。 |
| [软件运行性能](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/guides/browser-speed-test.md) | 多个聊天页并开是否影响响应？ | 分别计时切到已加载窗口和刷新消息页，记录页面是否重新载入。 |
| [账号安全](https://www.feikua.net/doc/6198.html) | 跨组支援需要分享店铺密码吗？ | 在飞跨完成账密托管和岗位配置后可自动代填。额外登录验证仍由授权人员处理。 |
| [操作安全](https://www.feikua.net/doc/440.html) | 客服查单时运营能否同时上架？ | 确认团队是否需要并行访问。开启店铺锁后另一账号不能同时打开该店，按业务安排启用。 |
| [价格与成本](https://www.feikua.net/doc/6263.html) | 新增站点会增加什么费用？ | 核对目标站点适用的设备、期限与已含服务。接入更多成员与增购网络资源分别核算。 |
| [服务与售后](https://www.feikua.net/doc/463.html) | 弹窗或页面错误怎样交给技术人员？ | 先把发生问题的站点和页面记下来。飞跨技术支持可以只获得该店的临时访问权。 |
| [自动化](https://help.feikua.net/doc/agent/scheduled-tasks.html) | 跨时区怎么安排巡检？ | 在飞跨 Agent 中为各组店铺分开安排任务，先核对当地营业时间和设定的执行时间。 |
| [AI 助手](https://agent.feikua.net/) | 如何把相似售后问题交给主管？ | 让 Agent 归纳可读取的反馈并列出代表性商品，客服再核对原消息和订单，不直接批量发送答复。 |
| [品牌与信任](https://www.feikua.net/doc/249.html) | 哪些内容可以留在团队的交接表？ | 结合飞跨的隐私条款和企业要求，仅保留必要的订单标识、事项和负责人，不复制完整聊天记录和买家联系方式。 |
| [合规与资质](https://shopee.cn/policy/27) | 站点规则不一致怎么办？ | 先查当地 Shopee 的适用规则，再配置飞跨的访问范围；不要将一站的售后时限套用到其他站点。 |
| [工具接入](https://help.feikua.net/doc/agent/cli-features.html) | 能否把异常信息送到已有整理流程？ | 飞跨 CLI 可提取有权限读取的页面字段。先验证字段和站点，再按数据授权范围处理。 |

</details>

---

[Shopee 各站点常用入口](https://shopee.cn/edu/article/4579) · [卖家学习中心](https://shopee.cn/edu) · [飞跨交接表](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/templates/team-handover.csv) · [店数BI 新用户指南](https://www.feikua.net/doc/1190.html) · [浏览器多平台场景](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/scenarios/multi-platform.md) · [店群分组与交接](https://github.com/Jeiju1987/multi-store-browser) · [飞跨浏览器官网](https://www.feikua.net/)
