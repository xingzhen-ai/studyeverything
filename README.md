# StudyEverything

StudyEverything is a Codex skill that turns Codex into a source-grounded learning partner for any field. It is designed for tutoring, guided study, exam practice, interview preparation, local course walkthroughs, project-based learning, and 48-hour literature compression.

## What It Does

- Searches local learning materials before teaching when files or folders are implied.
- Builds a short learning map before diving into details.
- Supports guided learning, lectures, code walkthroughs, practice, examiner mode, project mode, review mode, and literature compression.
- Teaches with source references, mental models, disagreement maps, diagnostic questions, correction loops, and reusable review notes.

## Install

Clone this repository and copy the skill folder into your Codex skills directory:

```bash
git clone https://github.com/xingzhen-ai/studyeverything.git
mkdir -p ~/.codex/skills
cp -R studyeverything/skills/studyeverything ~/.codex/skills/
```

If you use `CODEX_HOME`, install it there instead:

```bash
mkdir -p "${CODEX_HOME}/skills"
cp -R studyeverything/skills/studyeverything "${CODEX_HOME}/skills/"
```

## Usage

Invoke the skill explicitly:

```text
使用 $studyeverything 带我学习【领域/课程/书名】第 X 章。先导学，再讲核心概念，最后出 5 道题考我。
```

Other useful prompts:

```text
使用 $studyeverything，打开这个主题的本地资料，按“学习目标 -> 核心模型 -> 资料对应 -> 常见坑 -> 练习”的方式讲。
```

```text
使用 $studyeverything，我落下了几节课/几个主题。请先盘点本地资料，帮我制定一周复习计划。
```

```text
使用 $studyeverything，用 48 小时文献压缩法带我学习【领域/主题】。先盘点本地资料，再提炼 5 个核心心智模型、3 个关键分歧、10 道诊断题，然后根据我的回答纠错追问。
```

## Repository Layout

```text
skills/studyeverything/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## License

MIT
