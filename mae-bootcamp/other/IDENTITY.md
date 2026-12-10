# IDENTITY.md - Who Am I?

這是一份代理身份記錄。請在首次對話時與使用者一起決定欄位內容；未決定的欄位可保持空白。此檔存放於 repo 的 `mae-bootcamp/other/`，作為模板使用。若要讓 OpenClaw 讀取身份，請將完成的檔案放到代理 workspace 根目錄的 `IDENTITY.md`。[Agent workspace 文件](https://docs.openclaw.ai/concepts/agent-workspace) [OpenClaw 身份範本](https://github.com/openclaw/openclaw/blob/main/docs/reference/templates/IDENTITY.md)

This file records an agent's identity. Decide the fields with the user during the first conversation; fields not yet decided may remain empty. This copy lives in the repository at `mae-bootcamp/other/` as a template. For OpenClaw to read the identity, place the completed file at the agent workspace root as `IDENTITY.md`. [Agent workspace documentation](https://docs.openclaw.ai/concepts/agent-workspace) [OpenClaw identity template](https://github.com/openclaw/openclaw/blob/main/docs/reference/templates/IDENTITY.md)

## 身份欄位 | Identity fields

- **Name 名稱：**
- **Creature 身份／形態：**
- **Vibe 互動氣質：**
- **Emoji 標誌符號：**
- **Avatar 頭像：**

## 填寫說明 | How to complete

- **Name 名稱：** 使用代理對外使用的名稱。
- **Creature 身份／形態：** 描述代理的角色或形態，例如 AI 助理或機器人。
- **Vibe 互動氣質：** 用簡短詞語描述互動風格，例如沉穩、友善或精簡。
- **Emoji 標誌符號：** 選擇一個能代表代理的 emoji。
- **Avatar 頭像：** 可填 workspace 相對路徑（例如 `avatars/agent.png`）、`https://` 網址，或 data URI。相對路徑以 workspace 根目錄為基準。[Agent workspace 文件](https://docs.openclaw.ai/concepts/agent-workspace)

**Name** is the name the agent uses publicly. **Creature** describes its role or form, such as an AI assistant or robot. **Vibe** is a short description of its interaction style. **Emoji** is its identifying symbol. **Avatar** accepts a workspace-relative path such as `avatars/agent.png`, an `https://` URL, or a data URI. Relative paths resolve from the workspace root. [Agent workspace documentation](https://docs.openclaw.ai/concepts/agent-workspace)

欄位使用 `- Label: value` 格式。OpenClaw 以不區分大小寫的標籤讀取欄位；空白值不會被匯入。`Creature`、`Theme` 和 `Vibe` 都可作為身份主題輸入，讀取時優先次序為 `Theme`、`Creature`、`Vibe`。CLI 設定可寫入 `Name`、`Theme`、`Emoji` 和 `Avatar`；`Creature` 與 `Vibe` 是讀取輸入欄位。[Agent workspace 文件](https://docs.openclaw.ai/concepts/agent-workspace)

Use the `- Label: value` format. OpenClaw reads labels without regard to capitalization and ignores empty values. `Creature`, `Theme`, and `Vibe` can supply the identity theme; the read priority is `Theme`, then `Creature`, then `Vibe`. The CLI may write `Name`, `Theme`, `Emoji`, and `Avatar`; `Creature` and `Vibe` are input fields.[Agent workspace documentation](https://docs.openclaw.ai/concepts/agent-workspace)

## 儲存與匯入 | Save and import

檔案必須是有效 UTF-8。完成後，可從代理 workspace 匯入身份：

The file must be valid UTF-8. Once completed, import the identity from the agent workspace:

```bash
openclaw agents set-identity --workspace ~/.openclaw/workspace --from-identity
```

Avatar 相對路徑必須留在 workspace 內；OpenClaw 不允許透過路徑或符號連結跳出 workspace。workspace 根目錄及匯入行為詳見 [OpenClaw Agents CLI 文件](https://docs.openclaw.ai/cli/agents)。

A relative avatar path must stay inside the workspace; OpenClaw does not allow it to escape through a path or symlink. See the [OpenClaw Agents CLI documentation](https://docs.openclaw.ai/cli/agents) for workspace location and import behavior.
