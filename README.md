# XJTU-Links

一个面向西安交通大学学生的信息导航项目，将常用网站、校园服务入口，以及学院和书院的公开信息整理在同一发布目录中。页面主体采用静态资源，页脚浏览量由只读 Pages API 和定时统计 Worker 共同提供。

> 本项目由学生独立维护，并非西安交通大学官方网站。内容可能存在遗漏或错误，请以相关单位最新官方信息为准。

## 页面

- `index.html` 提供关键词搜索、分类与标签筛选、收藏和浅色／深色切换。手机端分区标题随列表滚动交接，站点卡片显示短域名或自定义入口名称，并提供打开、复制完整地址及适用的 WebVPN 操作。
- `_worker.js` 和 `_routes.json` 为本站的 `/api/visits` 提供只读统计接口。
- `cloudflare/visit-sync/` 提供独立统计 Worker 的源码和脱敏配置模板，`migrations/` 提供公开数据库结构。
- `404.html`：让不存在的路径明确返回 404，避免把首页误作敏感文件的成功响应。
- `assets/`：客户端图片和图标资源。
- `SECURITY.md`：安全问题的非公开报告方式和仓库安全边界。
- （暂时移除）`college/index.html`：学院、学部、书院及其公开信息的整理页，此部分仍在开发，所以里面的文字内容只是做了非常粗糙的整理。
- 添加了“合成大西交”游戏和“钱班入学指南”资料站的友情链接。

## 使用方式

### 线上查看

①https://xjtu-links.com/ ：主站

②https://xjtu-links.pages.dev/ ：已配置`301`，访问时会跳转至.com主站

③https://fjinzey-ctrl.github.io/xjtu-links/ ：已停用此Pages，会返回`404`

### 本地预览

下载当前Commit所有文件并解压后，直接打开 `index.html`。

为获得与线上更接近的路径行为，也可以在本目录启动任意静态文件服务器，例如：

```bash
python -m http.server 8000
```

随后访问 `http://localhost:8000/`。

本地静态服务器不会提供 Cloudflare D1 绑定，因此页脚浏览量会显示为 `--`，这是预期行为。

## 安全

不要向仓库提交 `.wrangler/`、`.env*`、`.dev.vars*`、API Token、Cookie、私钥、数据库文件或生产部署配置。提交前应检查 `git status` 与暂存区文件；漏洞报告方式见 [SECURITY.md](SECURITY.md)。

## 声明

本项目不代理登录，不保存统一身份认证凭据，也不保证第三方站点持续可用。

通过 WebVPN 访问时，用户仍需在西安交通大学 WebVPN 页面完成正常身份认证，并遵守学校网络与信息系统的使用规定。

学校名称、标识、网站内容以及页面中引用的第三方资源，其权利归各自权利人所有。

本仓库的开源许可证仅覆盖维护者拥有著作权的代码和原创内容。

## 另

`473af4d1743480d09dfb1684b902bdef.txt`文件是为了通过微信浏览器的安全验证，不必理会。

## 致谢

- [ESWZY/webvpn-dlut](https://github.com/ESWZY/webvpn-dlut)：WebVPN 地址转换原理与参考实现。
- [🕳️🕳️](mailto:neixianggonh@gmail.com)同学制作的“合成大西交”游戏。[跳转](http://47.99.48.177/)
- [Hanseason](mailto:hanseason652@gmail.com)同学牵头制作的“钱班新生指南”资料站。[跳转](https://qian-guide.com/)
- [XJTUToolBox](https://github.com/yan-xiaoo/XJTUToolBox)：西交 WebVPN 参数与校园工具项目组织方式参考。
- Cloudflare Pages：提供静态托管服务。

## 许可证

维护者拥有著作权的代码按 [GNU General Public License v3.0](LICENSE) 发布。你可以使用、研究、修改和再分发，但公开分发衍生版本时必须继续遵守 GPL v3.0 的相同开源义务。

**Copyright © 2026 Jinze.**
