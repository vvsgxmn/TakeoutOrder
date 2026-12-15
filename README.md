# 基于SpringBoot+Vue的外卖点餐系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向校园及周边餐饮场景的多端外卖点餐履约平台，针对传统订餐方式信息分散、商家制餐与骑手配送脱节以及配送距离与费用计算不透明等痛点，将店铺选餐下单、地址距离计价、商家接单出餐、骑手抢单配送与平台运营监管整合于统一平台，构建“选店点餐—接单出餐—抢单配送—送达结算”的全链路外卖履约闭环。

系统采用 SpringBoot + Vue3 + TypeScript 前后端分离架构，结合 Token 鉴权与角色注解实现普通食客、入驻商家、配送骑手与系统管理员四端协同；内置单店加购结算、收货地址至店铺配送距离与阶梯运费测算、订单全状态流转及操作异常日志审计等核心规则，适合作为毕业设计、课程设计与 O2O 配送系统参考。

## 主要功能模块

- **四角色鉴权与路由隔离**：支持普通食客、入驻商家、配送骑手与管理员四类角色登录，基于 Token 鉴权与路由守卫隔离各端工作台
- **店铺浏览与选餐点餐**：支持按分类与标签检索附近餐饮店铺，浏览菜品详情、加购下单并支持将心仪店铺或菜品加入收藏与心愿单
- **距离测算与模拟支付**：下单时关联收货地址自动计算至目标店铺的配送距离、预计送达时间及配送费，并支持模拟支付生成订单
- **我的订单与评价互动**：食客可在个人订单页实时追踪待接单、制作中、配送中与已送达等流转节点，收货后可对菜品店铺发表评价
- **商家工作台与订单处理**：入驻商家可在工作台查看本店营收概览、维护菜品上下架与店铺资料，并及时对新订单执行接单与出餐操作
- **骑手抢单大厅揽收**：待配送订单实时汇聚至骑手抢单大厅，直观展示取送距离与预计配送收入，支持骑手结合路线自主选单抢单
- **骑手配送与今日统计**：骑手可在我的配送页推进取餐送达状态并确认核销完成履约，系统自动汇总今日已送达单量与预计配送收益
- **全站资源与内容治理**：管理员可对平台店铺、菜品分类标签、全站订单、用户账号、广告横幅及公告通知进行集中维护与评价监管
- **运营仪表盘与日志审计**：依托 ECharts 仪表盘呈现平台订单与经营概览，同时持久化记录登录日志、操作日志与系统异常错误日志

## 技术架构

- **后端**：Spring Boot 2.5.5 + MyBatis-Plus + Druid + Token 鉴权 + Lombok
- **前端**：Vue 3.2 + TypeScript + Vue Router + Pinia + Ant Design Vue + Vite 4 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E5%BA%97%E9%93%BA%E7%82%B9%E9%A4%90.png" alt="店铺点餐" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E5%95%86%E5%AE%B6%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="商家工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E5%95%86%E5%AE%B6%E8%AE%A2%E5%8D%95.png" alt="商家订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E9%AA%91%E6%89%8B%E6%8A%A2%E5%8D%95%E5%A4%A7%E5%8E%85.png" alt="骑手抢单大厅" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E9%AA%91%E6%89%8B%E6%88%91%E7%9A%84%E9%85%8D%E9%80%81.png" alt="骑手我的配送" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/takeoutorder/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
