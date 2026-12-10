# TOOLS.md - Local Notes

This file records repository-specific working conventions for the Mechanical Engineering Self-Study Bootcamp. It is a local reference, not a course handout or a place to repeat general tool documentation. Keep credentials, tokens, private hostnames, and personal device details out of this tracked file.

## Repository map

Run repository commands from the clone root, the directory containing `README.md`.

- `mae-bootcamp/STUDY_PLAN.md` — Year 1–4 self-study route.
- `mae-bootcamp/courses/COURSE_INDEX.md` — index of 69 courses.
- `mae-bootcamp/courses/faculty-package/` — ENGG1110, ENGG1120, ENGG1130, MATH1510, and PHYS1110.
- `mae-bootcamp/courses/major-required/` — major-required courses.
- `mae-bootcamp/courses/electives/` — major electives grouped by stream and cross-disciplinary area.
- `mae-bootcamp/other/week-plans/` — weekly plans.
- `mae-bootcamp/other/subjects/` — subject notes.
- `mae-bootcamp/other/24_Week_Weekend_Bootcamp/` — weekend bootcamp material.
- `mae-bootcamp/other/demos/` — demos and snapshots.
- `mae-bootcamp/other/progress/Bootcamp_Progress.md` — progress record.

Use the README course index and study plan to confirm a course name, code, or placement before editing course material. Do not infer course codes from filenames.

## Working-tree checks

Before editing, identify existing work and stay within the requested file scope:

```bash
git status --short
git diff -- mae-bootcamp/other/TOOLS.md
```

After editing, inspect the target diff and status again:

```bash
git diff --check
git diff -- mae-bootcamp/other/TOOLS.md
git status --short
```

`git status` reports differences between the working tree, index, and `HEAD`; `git diff` without options shows unstaged changes relative to the index. Review the status output before staging anything. These commands are for inspection; staging, committing, and pushing require explicit task authorization. [1] [2]

## Course-document conventions

For course guides, follow the Deep Study Format documented in the root `README.md`: 5MM, 3DG, 10Q, 5DD, 10SL, and 5MR. These counts apply to course guides, not to indexes, study plans, or this tools note. Keep required equations dimensionally consistent, use SI units where suitable, identify real authors with supportable dates, and pair bilingual explanations where the README requires them. Python examples must run as written. Mermaid blocks must render in GitHub Markdown. [3]

Before adding a link, preserve the existing repository path and check that its target exists. Prefer relative links for files within this repository. Keep an index or overview focused on navigation and scope rather than converting it into a lecture.

## Markdown and diagram workflow

GitHub renders Mermaid diagrams when Mermaid syntax is placed in a fenced code block labelled `mermaid`. Check diagram syntax in a renderer before relying on it; GitHub's supported Mermaid version can differ from a locally installed renderer. [3]

Use the repository's existing Markdown conventions. Keep code fences paired and language-labelled. After editing, run `git diff --check`, inspect every changed link and code block, and preview Mermaid diagrams where present.

## Change-scope checklist

1. Confirm the repository root and inspect `git status --short`.
2. Read the target file and the relevant repository guidance before changing content.
3. Edit only the authorized path; avoid formatting unrelated files.
4. Run checks appropriate to the file: Markdown whitespace, links, executable code, and diagram rendering when present.
5. Review the final diff and verify that no unrelated files changed.
6. Do not commit or push unless the task explicitly requests it.

## 中文使用說明

本檔記錄這個機械工程自學 repo 的本地工作慣例，不是課程講義。不要在已追蹤檔案內放密碼、token、私人主機名稱或個人裝置資料。

從含有 `README.md` 的 clone 根目錄執行 Git 命令。課程代碼與歸屬以 `mae-bootcamp/courses/COURSE_INDEX.md` 和 `STUDY_PLAN.md` 為準。課程指南才使用 README 規定的 5MM、3DG、10Q、5DD、10SL、5MR；索引、課程地圖及本地工具備忘錄應保留導航用途，不套成講義。

修改前後都檢查 `git status --short`，以 `git diff --check` 找出空白錯誤，並仔細閱讀目標檔案的 diff。除非任務明確授權，勿 stage、commit 或 push。新增 Mermaid 時用 `mermaid` code fence，並實際 render；新增 Python 範例時執行測試。GitHub 的 Mermaid 渲染規則及 Git 檢查命令見下方官方文件。[1] [2] [3]

## References

[1]: https://git-scm.com/docs/git-status "Git status documentation"
[2]: https://git-scm.com/docs/git-diff "Git diff documentation"
[3]: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams "GitHub diagram documentation"
