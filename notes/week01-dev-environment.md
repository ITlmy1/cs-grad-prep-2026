# Week 01：开发环境与学习工作流

## 本周目标

建立适合研究生阶段长期学习的基础环境。

## 需要掌握的内容

### 1. Git

Git 是一个版本控制工具，用来记录文件的变化。

常用命令：

```bash
git init
git status
git add .
git commit -m "message"
git log
```

### 2.GitHub

GitHub 是一个代码托管平台，可以把本地 Git 仓库上传到云端。

常用流程：

```
git remote add origin 仓库地址git push -u origin main
```

### 3. Markdown

Markdown 是一种轻量级文档语法，适合写学习笔记。

常见语法：

```
# 一级标题## 二级标题- 列表项```bash代码块
```

### 4. AI 辅助学习  
  
AI 可以用来：  
  
- 解释概念  
- 生成学习计划  
- 检查笔记  
- 总结知识点  
- 辅助写 README 和日志  
  
## 本周产出  
  
- 一个 GitHub 学习仓库  
- 至少 5 篇学习日志  
- 一份 7–8 月学习计划  
- 一套长期学习记录流程

# Week 01 - Day 2 开发环境搭建记录

## 一、今日目标

今天的目标是完成研究生入学前自学所需的基础开发环境搭建，包括代码编辑器、Git、Node.js、Python、Java、Maven、Postman 和 Docker 等工具。

这些工具会在后续的项目开发、课程学习、算法练习、后端开发、前端项目和 AI 辅助编程中持续使用。

---

## 二、已检查的工具

| 工具               | 检查命令                  | 当前状态      | 备注  |
| ---------------- | --------------------- | --------- | --- |
| Git              | `git --version`       | 已完成 / 待解决 | 已完成 |
| VS Code / Cursor | `code .` / `cursor .` | 已完成 / 待解决 | 已完成 |
| Node.js          | `node -v`             | 已完成 / 待解决 | 已完成 |
| npm              | `npm -v`              | 已完成 / 待解决 | 已完成 |
| Python           | `python --version`    | 已完成 / 待解决 | 已完成 |
| pip              | `pip --version`       | 已完成 / 待解决 | 已完成 |
| Java             | `java -version`       | 已完成 / 待解决 | 已完成 |
| javac            | `javac -version`      | 已完成 / 待解决 | 已完成 |
| Maven            | `mvn -v`              | 已完成 / 待解决 | 已完成 |
| Docker           | `docker --version`    | 已完成 / 待解决 |     |
| Postman          | 打开软件                  | 已完成 / 待解决 | 已完成 |

---

## 三、今日完成内容

### 1. 编辑器

今日安装或检查了 VS Code / Cursor，并尝试使用编辑器打开本地学习仓库。

仓库路径：

```bash
F:\cs-grad-prep-2026
```

---

### 2. Node.js 环境

执行检查命令：

```bash
node -v
npm -v
```

测试内容：

```bash
npm init -y
```

结果：

```text
填写你的测试结果
```

---

### 3. Python 环境

执行检查命令：

```bash
python --version
pip --version
```

测试代码：

```python
print("Hello, Python")
```

结果：

```text
填写你的测试结果
```

---

### 4. Java 环境

执行检查命令：

```bash
java -version
javac -version
```

测试代码：

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, Java");
    }
}
```

结果：

```text
填写你的测试结果
```

---

### 5. Maven 环境

执行检查命令：

```bash
mvn -v
```

结果：

```text
填写你的测试结果
```

---

### 6. Docker 环境

执行检查命令：

```bash
docker --version
```

如已成功运行 Docker，可继续记录：

```bash
docker run hello-world
```

结果：

```text
填写你的测试结果
```

---

## 四、遇到的问题

今天遇到的问题如下：

对应解决方式：

---

## 五、今日总结

今天主要完成了基础开发环境的安装与验证。相比单纯安装软件，更重要的是学会使用命令行检查环境是否可用。

后续学习中，如果某个项目无法运行，第一步应该先检查：

```bash
git --version
node -v
npm -v
python --version
java -version
mvn -v
docker --version
```

这可以帮助我快速判断问题是代码问题、环境问题，还是工具配置问题。