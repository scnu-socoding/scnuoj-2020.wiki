> 施工中，忙着迭代没时间写文档了呜呜呜。要部署的话就是 JNOJ 那一套把 LNMP 配好就行啦（PHP 最好是 7.2 哦），但是要 `composer install` 一下才行，另外 `scnuoj-patches` 下有一个补丁在 `composer install` 完可以打一个避免敲 LaTex 时下标的下划线被识别为倾斜了～ 如果是要魔改当自己学院 OJ 的话欢迎发 issue 提问哦毕竟这个 OJ 有些地方处理得确实不够好。

欢迎来到 SCNUOJ 开发者维基！我们希望这个维基可以帮助你参与到 SCNUOJ 这个项目中来。

如果你是 SCNUOJ 使用者，[SCNUOJ 帮助页面](https://oj.socoding.cn/wiki/index) 可能会更好地解答你的疑惑，请先阅读那里的信息。

## SCNUOJ 有何特色？为什么基于 JNOJ 开发？

当前我们有着这么一些需求：

- 希望利用小组功能管理程序设计课程作业。
- 希望提供交流讨论功能，营造良好互助氛围。
- 希望引入助教角色，即题目管理员以协助我们上传题目。
- 希望有一个强大的造题系统，希望有 Testlib 支持。

由于时间短任务重，而 JNOJ 是最接近我们需求的在线判题系统，所以 SCNUOJ 基于 JNOJ 开发。

JNOJ 的 [自述文件](https://github.com/shi-yang/jnoj/blob/master/README.md) 提供了一些功能特性信息，可供参考。

SCNUOJ 在 JNOJ 的基础上做了大量修改。[发行注记](https://github.com/SCNU-SoCoding/scnuoj/releases/) 记录了已经发布的变化。

## SCNUOJ 用了哪个框架？

站点采用了基于 PHP 的 MVC 框架 Yii 2，如果你接触过任意的 MVC 框架，应该可以很快上手。

判题机部分逻辑取自 HUSTOJ，安全性主要通过限制系统调用保障。

## 如何部署 SCNUOJ？

## 如何深入了解这个项目？

TODO

## 版本信息

在生成当前稳定版本和开发版本信息如下：

| 分支 | 版本 | 描述 | 部署状态 | 发行说明 | 
|:---:|:---:|:---:|:---:|:---:|
| `master` | 2020.x | 当前稳定版本 | [外网](https://oj.socoding.cn/) / [校园网](http://10.191.65.243:5000/) | [发行说明](https://github.com/SCNU-SoCoding/scnuoj/releases/tag/2020) |
| `next` | 2021.x | 当前开发版本 | [校园网](http://10.191.65.243:5050/) | N/A |