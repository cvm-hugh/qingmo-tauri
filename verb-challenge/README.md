# Verb Challenge · 动词三态挑战

**Version / 版本：V1.3 · JJ4**

A lightweight, standalone browser game for practising the three forms of English verbs.  
一款用于英语动词三态高频、自主练习的轻量级网页游戏。

## 中文说明

### 项目定位

适用于课堂随机抽查、学生家庭自主练习及口头背诵检测。支持电脑横屏、课堂触屏与手机竖屏，所有设备均采用 V1 → V2 → V3 的纵向答题结构。

### 词库与游戏模式

当前内嵌 JJ4 教材附录第177–179页的不规则动词三态词库，共91个去重动词。每轮随机抽取5个不同动词；题库不足5词时使用全部可用词汇。正确答案位置随机，普通与高迷惑性干扰项预先录入，避免将教材认可的合法变体作为错误选项。

| 模式 | 玩法 | 单题时间 |
| --- | --- | --- |
| Easy | V2、V3各二选一：1个正确项＋1个普通干扰项 | 7秒 |
| Normal | V2、V3各三选一：1个正确项＋1个普通干扰项＋1个高迷惑性干扰项 | 7秒 |
| Hard | V2、V3各三选一：1个正确项＋2个高迷惑性干扰项 | 7秒 |
| Spelling | 使用内置小写 QWERTY 键盘独立拼写 V2、V3；支持删除和切换作答框，不调用系统输入法 | 不限时 |
| Review | 口头背诵三态，查看答案并自主记录正误；中文提示帮助理解操作 | 背诵7秒，核对不限时 |

### 交互与反馈

- 首页选择词库及模式后开始挑战；一轮内模式锁定。
- 选择题和拼写题允许自由作答顺序及提交前修改，点击 Check 后统一判分。V2、V3均正确才得1分；限时模式未及时提交判错。
- 提交前选中项采用中性灰色；提交后以绿色表示正确、红色表示错选。答对后停留1.5秒自动下一题；答错或超时展示正确三态，配小字号中英双语朗读提示（Read them aloud. / 再出声读一遍，加深记忆），手动点击 Next。
- Review 不计分；点击 Show Answer 停止计时，再以对勾或叉号自评。超时自动展示答案并标记为需要复习。
- 结果页居中展示三态及逐词正误，支持截图；随机鼓励语肯定学习成果、练习行为与信心。Review 不显示分数。
- Retry Mistakes 仅重练本轮错词，不补新词、不累积历史错题库；全部正确时隐藏该入口。Next Round 使用同一题库和模式重新随机抽题；Back to Menu 返回主页。

### 使用与部署

下载本目录的 [index.html](index.html)，直接用现代浏览器打开即可。HTML、CSS、JavaScript、词库和鼓励语均内嵌在单个文件中，不需要另行下载 JSON、安装依赖或启动后端。支持离线练习，也可以将该文件部署到任意静态网站服务器。

无需学生账号，不使用数据库或浏览器持久化存储；当前轮次及错词只保留在页面运行内存中，关闭或刷新页面即清除。公开托管时请遵守教材内容的使用与传播授权。

本目录为独立项目，不依赖轻墨 Markdown 编辑器的源码或 Tauri 构建环境。当前 GitHub 提交用于源码保存，未将本目录配置为公开游戏访问站点。

---

## English

### Overview

Verb Challenge is a lightweight browser-based practice tool for classroom quick checks, independent home practice and oral recall. Its responsive interface supports desktop, classroom touchscreens and mobile devices, with a consistent vertical V1 → V2 → V3 layout.

### Word bank and game modes

The current built-in word bank contains 91 unique irregular verbs transcribed from the JJ4 appendix (pp. 177–179). A standard round randomly samples five distinct verbs, or all available verbs if the bank contains fewer than five. Correct-answer positions are shuffled. Ordinary and tricky distractors are prepared in advance, and accepted textbook variants are excluded from distractor pools.

| Mode | Activity | Time per question |
| --- | --- | --- |
| Easy | Two choices each for V2 and V3: one correct answer and one ordinary distractor | 7 seconds |
| Normal | Three choices each: one correct answer, one ordinary distractor and one tricky distractor | 7 seconds |
| Hard | Three choices each: one correct answer and two tricky distractors | 7 seconds |
| Spelling | Independently spell V2 and V3 using the built-in lowercase QWERTY keyboard, including delete and field switching, without opening the system input method | Untimed |
| Review | Recall the three forms aloud, reveal the answer and self-assess, with Chinese instructions | 7 seconds for recall; untimed self-check |

### Interaction and feedback

- Choose a word bank and mode in the menu. The mode stays fixed during a round.
- In choice and spelling modes, either answer may be entered first and revised before pressing Check. Both forms must be correct to earn one point. A timed question not submitted before the deadline is marked incorrect.
- Neutral grey indicates selection before submission; green and red indicate correct and incorrect choices afterwards. Correct responses advance automatically after 1.5 seconds. Incorrect or timed-out responses display the correct three forms prominently, accompanied by a small bilingual read-aloud prompt and a manual Next button.
- Review mode is unscored. Show Answer stops the timer and reveals the forms for an honest self-check. A timeout reveals the answer and marks the verb for further review.
- The centred results table shows all three forms and individual outcomes for easy screenshots. Randomised encouragement recognises achievement, effort and confidence. Review results contain no numerical score.
- Retry Mistakes practises only the incorrect verbs from the current round, without adding new words or building a historical mistake database. It is hidden when all answers are correct. Next Round starts another random round with the same settings; Back to Menu returns to the home screen.

### Run and deploy

Download [index.html](index.html) and open it in a modern browser. The HTML, CSS, JavaScript, word bank and encouragement messages are all embedded in this one file. No separate JSON file, installation, dependencies or backend is required. The game works offline and can be hosted on a static web server.

No student accounts, database or persistent browser storage are used. Round results and mistakes exist only in page memory and are cleared on refresh or close. Ensure appropriate rights to distribute textbook-derived material before public hosting.

This directory is a standalone project and does not depend on Qingmo's Markdown editor or Tauri build environment. The current GitHub commit is a source-code backup; a public game site has not been configured for this directory.
