# Learning Log
基于 Django 的学习日志网站

## 项目介绍
Learning Log 是一款个人学习记录网页应用。可以注册登录，建立不同的学习主题，持续添加笔记，记录学习过程与心得，是 Django 入门实战项目。

## 项目截图
![首页](assets/screenshot-home.png)
![学习主题页面](assets/screenshot-topics.png)
![登陆页](assets/screenshot-login.png)
![注册页](assets/screenshot-register.png)

## 技术栈
- Python
- Django
- Bootstrap 5
- SQLite

## 主要功能
- 用户注册、登录、登出
- 学习主题：创建、查看、编辑、删除
- 学习笔记：新增、修改、删除
- 响应式页面布局，适配不同设备

## 本地运行步骤
```bash
# 拉取代码
git clone https://github.com/xiaxiakong-coder/learning-log-web-application.git
cd learning-log-web-application

# 创建虚拟环境
python3 -m venv .venv
source .venv/bin/activate

# 安装依赖包
pip install -r requirements.txt

# 数据库迁移
python manage.py migrate

# 启动开发服务器
python manage.py runserver
```
打开浏览器访问：`http://127.0.0.1:8000`
