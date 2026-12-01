# [babel/website](https://babel.docschina.org/)

<<<<<<< HEAD
这是 [babel.docschina.org](https://babel.docschina.org/) 网站的源代码；请随意对我们的文档提出更改建议！

- 当前: `cn-v7` 分支被部署到 https://babel.docschina.org/

### 设置

Node: 检查 Node 是否安装了 10.19.0 及以上版本。你可以通过 node -v 检查。
=======
[![Covered by Argos Visual Testing](https://argos-ci.com/badge-large.svg)](https://app.argos-ci.com/babel/website/reference)

This is the source for the [babeljs.io](https://babeljs.io) website; feel free to suggest changes to our docs!

| Branch name | Website                 |
| ----------- | ----------------------- |
| `main`      | <https://babeljs.io>    |
| `7.x`       | <https://v7.babeljs.io> |
| `6.x`       | <https://v6.babeljs.io> |

## Setup

Node: Check that Node is installed with version 20.5.0 and up. You can check this with `node -v`.
>>>>>>> 295446f06df68fa25af7bfeb859d4fc68de4e3f7

Yarn: 确保已经安装 Yarn 1 并且版本号 >= 1.19.0。

```shell title="Shell"
git clone git@github.com:babel/website.git
yarn && yarn bootstrap
```

- 接下来仅需要运行 `yarn start` （在 package.json 中检查该脚本）。

<<<<<<< HEAD
### 为网站作出贡献
=======
## Contributing to the website
>>>>>>> 295446f06df68fa25af7bfeb859d4fc68de4e3f7

为了使所有 Babel 的包中的文档保持同步，文档现在直接位于这个存储库中。 [`babel/babel`](https://github.com/babel/babel) 中的 README 是 [自动生成的](https://github.com/babel/babel/blob/main/scripts/generators/readmes.js) 并指向这个文档。

你可能想让自己熟悉 [docusaurus](https://docusaurus.io/docs/en/installation) 来使网站有重大变化。

<<<<<<< HEAD
#### 寻求支持？
=======
### Looking for support?
>>>>>>> 295446f06df68fa25af7bfeb859d4fc68de4e3f7

有关贡献的问题和支持，请加入我们的 [Slack 社区](https://slack.babeljs.io/) 的 `#website` 频道，或直接在 [这里](https://babeljs.slack.com/messages/website).
