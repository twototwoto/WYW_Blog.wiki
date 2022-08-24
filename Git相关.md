日常开发过程中，我们基本都会使用 Git 管理代码，使用 Git 涉及初始化 Git、代码变动后，git commit、git push （checkout、rebase、merge等）操作。

开发过程中，为了保证提交信息符合一定的格式，npm 有部分插件可以帮我们生成 commit 信息（如 [commitizen](https://github.com/commitizen/cz-cli)），可以帮我们检查提交的信息是否符合指定格式（如 [validate-commit-msg](https://github.com/kentcdodds/validate-commit-msg)、[commitlint](https://github.com/conventional-changelog/commitlint)、[husky](https://github.com/typicode/husky) ），可以帮我们生成版本信息（如[conventional-changelog](https://github.com/ajoslin/conventional-changelog)、[Standard Version](https://github.com/conventional-changelog/standard-version)）。

VSCode 的 **git-commit-plugin** 插件可以帮开发者生成 commit 模板信息

插件应用范围可以控制全局应用或项目级控制。如 commit 信息可以考虑控制在全局级别（commitizen），如项目格式检测可以考虑控制在项目级别（husky）。

## # 参考学习网址
- [Commit message 和 Change log 编写指南](https://www.ruanyifeng.com/blog/2016/01/commit_message_change_log.html)
- [Git 原理入门](https://www.ruanyifeng.com/blog/2018/10/git-internals.html)
- [常用 Git 命令清单](https://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)
- [Git Commit Message规范](https://kahnsen.github.io/kahnblog/2020/05/15/Git-Commit-Message%E8%A7%84%E8%8C%83/)
- [Improve your Git Commit workflow](https://medium.com/@sandro.miguel.marques/improve-your-git-commit-workflow-d0912edbbb88)
- [Automatically generate and release a changelog using Node.js](https://blog.logrocket.com/automatically-generate-and-release-a-changelog-with-node-js/)