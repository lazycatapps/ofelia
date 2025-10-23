# Ofelia for Lazycat Platform

## 项目简介

Ofelia 是一个现代化的 Docker 环境任务调度器,采用 Go 语言开发。本项目将 Ofelia 移植到 Lazycat 平台上部署,让用户可以通过 Lazycat 平台一键部署这个强大的容器化任务调度系统,轻松实现自动化任务管理。

作为传统 cron 调度器的现代化替代方案,Ofelia 专为容器化环境设计,提供了更灵活的配置方式和更强大的功能。

## 主要功能

Ofelia 提供以下核心能力:

- **Docker 原生集成** - 直接在运行中的 Docker 容器内执行命令,利用 Docker API 实现类似 `docker exec` 的功能
- **多种任务类型** - 支持在运行容器中执行、创建临时容器执行、主机系统执行、Swarm 服务执行等四种任务模式
- **灵活的配置方式** - 支持通过 INI 配置文件或 Docker 容器标签两种方式配置任务
- **标准 Cron 表达式** - 使用标准 cron 表达式(如 `@hourly` 或 `0 1 * * *`)进行任务调度
- **轻量高效** - 使用 Go 语言开发,资源占用低,性能优秀

## 致谢

本项目的成功离不开以下贡献者:

- **Ofelia 开发团队** - 感谢创建并维护这个优秀的 Docker 任务调度解决方案
- **开源社区贡献者** - 感谢所有为 Ofelia 生态系统做出贡献的开发者
- **Lazycat 平台** - 提供便捷的一键部署能力,让用户能够轻松使用各种开源应用

## 版权说明

- 本打包配置使用 MIT License 许可证
- Ofelia 软件本身采用 MIT License 许可证,体现其开源承诺
- Copyright (c) 2025 Lazycat Apps

## 相关链接

- Ofelia 官方仓库: https://github.com/mcuadros/ofelia
- Lazycat 平台: https://lazycat.cloud
- Ofelia 官方文档: https://github.com/mcuadros/ofelia/blob/master/README.md

---

通过 Lazycat 平台,您无需手动配置 Docker 环境,即可一键部署 Ofelia 任务调度器,开始您的自动化之旅。
