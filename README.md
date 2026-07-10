<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.4-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-5.7-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/ThinkPHP-8-67C23A?style=for-the-badge&logo=thinkphp&logoColor=white" alt="ThinkPHP">
  <img src="https://img.shields.io/badge/uni--app-Vue3-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white" alt="uni-app">

</p>

<p align="center">
  <h1 align="center">🚀 获客大师</h1>

  <p align="center">帮助个人、团队在 <b>抖音、快手、小红书</b> 等平台实现跨平台流量引导到微信私域。</p>
</p>






---

## 🎯 核心能力

| 能力 | 说明 |
|:---:|---|
| 🌐 **微信外链** | 生成微信外链跳转链接，一键跳转微信添加好友 |
| 📋 **抖音卡片** | 生成抖音卡片，合规私域引流 |
| 🔗 **活码短链** | 生成短链接，引流更高效 |

---

## 🛠 技术栈

| 层级 | 技术 | 说明 |
|:---|:---|:---|
| 后端 | ThinkPHP 8 | 轻量级高性能 PHP 框架 |
| 前端 | Uni-App (Vue 3) | 跨端多平台前端方案 |
| 数据 | MySQL | 稳定可靠的关系型数据库 |
| 存储 | 阿里云 OSS | 图片、文件云端存储 |
| 支付 | 微信支付 + 支付宝 | 双支付通道 |

---

## 🔥 功能详情

### 🔗 微信外链/抖音卡片

- 创建、编辑、删除
- 支持 `domain.com/c/{code}` 、 `domain.com/code/{code}` 和 `{code}.domain.com` 三种访问方式
- 支持 **跳转微信、跳转网页、抖音卡片、快手卡片** 等多种渠道类型
- 自定义卡片标题、描述、图标、落地页模板可视化DIY
- 自动记录访问日志（设备 / 系统 / 浏览器 / IP）

### 📱 活码短链

- 创建、编辑、删除
- 支持 `domain.com/s/{code}` 一种访问方式
- 自动记录访问日志（设备 / 系统 / 浏览器 / IP）

### 👤 用户系统

- 微信注册、登录
- 账号密码注册、登录

### 👥 推广大使

- 邀请码裂变机制，一二级佣金自动结算
- 佣金提现

### 👑 会员套餐

- 多等级套餐，差异化额度
- 试用期机制，到期自动降级与数据清理

### 💳 支付系统

- 微信支付 + 支付宝双通道
- 支持会员套餐购买与积分充值
- 优惠券系统：固定金额、总价折扣、兑换码

### 📡 公众号管理

- 自定义菜单
- 被关注回复、关键词回复
- 模板消息

### ⏰ 定时任务

- 过期日志、订单、会员数据、OSS 文件自动清理

### 🔄 在线更新

- 后台一键检查更新、在线升级
- 更新日志查看

### 🖼 素材库

- 图片、文件统一管理
- 支持 OSS 云端存储，上传即用

---

## 🚀 快速开始

### 📋 环境要求

| 依赖 | 版本 |
|:---|:---|
| PHP | 8.4 |
| MySQL | 5.7 |

### 📦 安装步骤

**1. 配置网站**

- 运行目录 `public`
- 默认文档 `index.html`、`index.php`
- 伪静态：

```nginx
location ~ ^/(c|s|api)(/.*)?$ {
    if (!-e $request_filename) {
        rewrite ^(.*)$ /index.php?s=$1 last;
    }
}

location / {
    try_files $uri $uri/ /index.html;
}
```

**2. 开始安装**

访问 `http(s)://你的域名/install` 进入安装向导，按提示填入数据库等信息即可完成安装。

---

## 📡 API 路由

| 层级 | 前缀 | 认证 | 说明 |
|:---|:---|:---|:---|
| 公开 | `/api/` | 无 | 公开业务 |
| 用户 | `/api/` | Bearer Token | 私有业务 |
| 管理 | `/api/admin/` | Admin Token | 后台业务 |

---

## ⚠️ 提醒

该软件仅适用于辅助日常工作，提高工作效率，减轻人力。请勿用于诈骗、黑灰产业，如有此类行为，后果自负。

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，可自由使用、修改、商用。

---

<p align="center">
  <b>Made with ❤️ by <a href="https://huying.xyz">HuYing</a></b>
</p>
