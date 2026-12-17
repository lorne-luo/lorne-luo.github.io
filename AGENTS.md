# 项目说明

- 这是 Lorne Luo 的个人简历和项目展示站点，使用 Jekyll 和 GitHub Pages。
- 生产站点地址为 `https://cv.luotao.net/`。根目录的 `CNAME` 记录自定义域名 `cv.luotao.net`。更新站点地址或 canonical 链接时，请与生产域名保持一致。

## 文件入口

- `index.html` 是简历首页。
- `employment/` 和 `_posts/` 存放工作经历与项目详情，共用 `_layouts/showcase.html` 布局和 `assets/showcase.css` 样式。
- `_config.yml` 存放 Jekyll 配置和主题数据。

## 本地预览

首次运行时执行 `bundle install`。使用 `bundle exec jekyll serve` 启动预览，访问 `http://localhost:4000/`。修改 `_config.yml` 后重启预览服务。
