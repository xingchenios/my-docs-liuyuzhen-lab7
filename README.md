# 开源软件开发课程文档

使用MkDocs和Material主题编写课程实验文档，通过GitHub Actions自动构建并将静态文件部署到gh-pages分支。

网站地址：https://xingchenios.github.io/my-docs-liuyuzhen-lab7/

四个页面：首页、关于、指南、API。

## 本地使用

```sh
python -m pip install mkdocs-material
mkdocs serve
mkdocs build
```

main分支保留文档源文件和工作流；gh-pages分支保存构建产物。

自动部署只监听main分支中docs/**和mkdocs.yml的修改。仅修改工作流文件不会触发此工作流。
