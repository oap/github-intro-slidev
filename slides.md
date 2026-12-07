---
theme: default
title: Introduction to GitHub
transition: slide-left
mdc: true
---

<!-- ==================== 1. HOOK (钩子) ==================== -->
# 还在靠发压缩包协作写代码？

<div class="mt-8 space-y-3 text-xl font-mono">
  <div v-click v-motion :initial="{ x: -40, opacity: 0 }" :enter="{ x: 0, opacity: 1 }">
    📦 project_v1.zip
  </div>
  <div v-click v-motion :initial="{ x: -40, opacity: 0 }" :enter="{ x: 0, opacity: 1 }">
    📦 project_final_v2.zip
  </div>
  <div v-click v-motion :initial="{ x: -40, opacity: 0 }" :enter="{ x: 0, opacity: 1 }" class="text-red-500 font-bold">
    🔥 project_final_真的最终版_改.zip
  </div>
</div>

<!--
【动效思路】对应 Lens 25/26 弹簧入场 + 堆叠排版。
每按一次空格，混乱的文件名从左侧弹入，3 秒内引发学生共鸣。
-->

---
transition: slide-up
layout: center
class: text-center
---

<!-- ==================== 2. ASK (提出定义) ==================== -->
# 什么是 GitHub？

<div v-click class="mt-6 text-2xl opacity-90">
  把 <strong>代码托管</strong>、<strong>版本控制</strong> 与 <strong>团队协作</strong> 合二为一的开发平台
</div>

<div v-click class="mt-8 flex justify-center gap-6 text-sm opacity-75">
  <span>🌐 Web 界面</span>
  <span>💻 CLI 命令行</span>
  <span>🤝 异步协作流</span>
</div>

<!--
【动效思路】用 slide-up 向上推走上一页的“混乱”，对应 Lens 01 推镜聚焦。
留白要大，让学生一眼记住一句话定义。
-->

---
transition: slide-left
---

<!-- ==================== 3. WORK · Part 1 (GitHub Flow) ==================== -->
# 核心工作流：GitHub Flow

~~~~md magic-move
~~~bash
# 1. 创建独立分支，不直接改 main
git checkout -b feature/login
~~~
~~~bash
# 2. 本地开发并提交快照
git checkout -b feature/login
git add .
git commit -m "feat: add user login"
~~~
~~~bash
# 3. 推送到远端，发起 Pull Request
git push -u origin feature/login
# -> 在 GitHub 上打开 PR，邀请队友 Review
~~~
~~~~

<!--
【动效思路】用 Shiki Magic Move 实现“代码平滑变形”，对应 Lens 09 元素延续。
不用切页，学生能直观看到命令是如何一步步推进的。
-->

---
transition: slide-left
layout: two-cols
---

<!-- ==================== 4. WORK · Part 2 (协作场景) ==================== -->
# 不只是存代码，更是协作舞台

<v-clicks>

- **Issues**：追踪 Bug 与需求拆解
- **Pull Requests**：逐行 Code Review
- **Discussions**：开放式技术讨论

</v-clicks>

::right::

<div v-click class="ml-6 p-4 rounded-lg border border-gray-500/30 bg-gray-500/10">
  <div class="font-bold text-green-500">✓ PR #42 Approved</div>
  <div class="mt-2 text-sm opacity-80">
    - [x] 单元测试通过<br>
    - [x] 代码风格检查通过<br>
    - [x] 两位同学已完成 Review
  </div>
</div>

<!--
【动效思路】对应 Lens 38 清单 + Lens 40 多人协作。
左侧逐条讲概念，最后一步右侧亮出 PR 审批清单卡片。
-->

---
transition: slide-up
---

<!-- ==================== 5. PROOF (四大核心价值) ==================== -->
# 为什么全球开发者都在用？

<div class="grid grid-cols-2 gap-4 mt-8">
  <div v-click class="p-4 rounded border border-blue-500/30">
    <strong>🤖 Powered by AI</strong><br>
    <span class="text-sm opacity-80">Copilot 辅助编码与自动审查</span>
  </div>
  <div v-click class="p-4 rounded border border-green-500/30">
    <strong>🤝 Collaboration</strong><br>
    <span class="text-sm opacity-80">透明的异步协作与代码评审</span>
  </div>
  <div v-click class="p-4 rounded border border-purple-500/30">
    <strong>⚡ Productivity</strong><br>
    <span class="text-sm opacity-80">GitHub Actions 自动化 CI/CD</span>
  </div>
  <div v-click class="p-4 rounded border border-orange-500/30">
    <strong>🔒 Security</strong><br>
    <span class="text-sm opacity-80">自动扫描依赖漏洞与密钥泄露</span>
  </div>
</div>

<!--
【动效思路】对应 Lens 28 交错入场 (Stagger) + 13 卡拍节奏。
按 4 下空格依次点亮 2x2 网格，节奏干脆利落。
-->

---
transition: fade
---

<!-- ==================== 6. HANDOFF (过渡到实操) ==================== -->
# 接下来：亲手跑通一遍

<v-clicks>

1. Fork 课堂示例仓库到你的账号
2. 创建一个以你名字命名的 Branch
3. 修改 `README.md` 并提交一个 Pull Request
4. 给同桌的 PR 留一条 Review 评论

</v-clicks>

<!--
【动效思路】对应 Lens 11/21 过渡与虚实切换。
用最干净的 fade 切入实操清单，把注意力从“听讲”拉回“动手”。
-->

---
transition: fade
layout: end
---

<!-- ==================== 7. CLOSE (定版收尾) ==================== -->
# Start Your First GitHub Flow

<div class="mt-4 text-lg opacity-75">
  课堂仓库：github.com/your-org/intro-lab
</div>

<!--
【动效思路】对应 Lens 32 张弛节奏 (Breath) + Lens 64 品牌定版。
不加多余动效，留出时间让学生扫码或输入仓库地址。
-->
