#### 1. 准备阶段（项目初始化）

- **组长**：创建远程仓库（GitHub/Gitee/GitLab），配置好 `.gitignore`（这一点极其重要！Python 的 `__pycache__`，C++ 的 `.o` `.exe` 文件绝对不能传上去，否则冲突不断）。
- **全员**：`git clone` 下来。

#### 2. 开发阶段（日常循环）

假设你要开发“静态分析模块”中的“污点分析”功能：

- **第一步：同步最新代码** 每次开工前，先切回主分支并拉取最新代码，防止基于旧代码开发。

  ```Bash
  git checkout main
  git pull origin main
  ```

- **第二步：创建并切换功能分支** 分支命名建议：`feature/功能名` 或 `fix/bug名`。

  ```Bash
  git checkout -b feature/taint_analysis
  ```

- **第三步：写代码、提交** 在你的分支上尽情修改。

  ```Bash
  git add .
  git commit -m "完成污点分析的数据源追踪功能"
  # 建议多 commit，每完成一个小点就 commit 一次，相当于游戏存档
  ```

- **第四步：推送到远程** 代码写得差不多了，推送到服务器。

  ```Bash
  git push origin feature/taint_analysis
  ```

#### 3. 合并阶段（最关键的一步）

- **第五步：发起 Pull Request (PR) / Merge Request (MR)**
  - 去 GitHub/Gitee 网页上，点击“New Pull Request”。
  - 选择你的分支 `feature/taint_analysis` 合并到 `main`。
  - **关键点**：在群里喊一声：“我写完污点分析了，@组长 或 @某队友 帮我 Review 一下代码！”
- **第六步：Code Review（代码审查）**
  - 队友大概看一眼代码：有没有把配置文件（比如数据库密码）写死？有没有明显的逻辑死循环？格式乱不乱？
  - 如果有问题，在网页上评论，你改完再 push（PR 会自动更新）。
  - 如果没问题，队友点 **Approve/Merge**。
- **第七步：删除分支**
  - 合并成功后，删除远程和本地的 `feature/taint_analysis` 分支，保持清爽。