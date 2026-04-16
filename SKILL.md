---
name: wechat-publisher
description: "Converts Markdown articles to styled HTML and publishes them to a WeChat Official Account draft box. Handles AI-driven creative HTML generation, local image uploading to WeChat CDN, default cover assignment, and WeChat editor compatibility fixes. Use when the user says '发布到微信', '推送到公众号', '微信文章发布', or asks to publish an article to WeChat."
allowed-tools: Read, Write, Edit, Bash, Glob, AskUserQuestion
---

# WeChat Publisher Skill

Convert a Markdown article into WeChat-compatible HTML and publish it to the draft box with zero manual intervention.

## Workflow

### Step 1: Read Markdown and Extract Title

Read the user's Markdown file using the Read tool.

Separate the title from the body content:
- If the first line starts with `#`, use it as the title and the rest as body content.
- Otherwise, use the filename (without `.md`) as the title.

Only pass the **body content** (without the title line) to the next step.

### Step 2: Generate HTML

Read `references/AI_CONVERTER_PROMPT.md` and follow its instructions to convert the body content into creative, WeChat-compatible HTML.

**Key constraints** (full details in the reference file):
- Allowed tags: `p`, `br`, `strong`, `em`, `span`, `img`, `a`, `table`, `tr`, `td`
- All styles must be inline with `!important`
- Forbidden: `div`, `section`, `class`, `id`, SVG, animations, emoji
- Preserve all image `src` paths exactly as-is

Save the output to `/tmp/article_styled.html`.

### Step 3: Upload Images

Scan the HTML for local image paths and upload each one to WeChat:

```bash
python3 ~/.claude/skills/wechat-publisher/scripts/image_uploader.py <image_path>
```

**Validation**: Confirm each upload returns a `media_id` and `url` before replacing the `src` in the HTML. If an upload fails, report the error to the user and skip that image rather than halting the entire workflow.

Replace each local `src` with the returned WeChat CDN URL.

### Step 4: Publish Draft

```bash
python3 << 'EOF'
import sys, os
sys.path.insert(0, os.path.expanduser('~/.claude/skills/wechat-publisher/scripts'))
from publisher import WeChatPublisher

with open('/tmp/article_styled.html', 'r', encoding='utf-8') as f:
    content = f.read()

publisher = WeChatPublisher()
result = publisher.create_draft(
    title="文章标题",
    content=content,
    thumb_media_id="",
    digest="",
    content_base_dir="/path/to/article/directory"
)

print(f"Draft media_id: {result['media_id']}")
EOF
```

The `create_draft()` method automatically:
- Assigns a default black cover (`assets/default_cover.png`) when no cover is provided
- Strips inter-tag whitespace, adds `!important` to all styles, disables `text-indent`, and removes unsupported properties (`box-shadow`, `transform`, etc.)
- Reads `author` from `config.json` if not passed explicitly
- Retries once with a refreshed `access_token` on token-expiry errors (40001/42001)

**Validation**: Check the response for `media_id`. If the API returns an `errcode`, the publisher raises an exception with a Chinese error message and resolution steps — surface this to the user.

### Step 5: Clean Up

```bash
rm -f /tmp/article_styled.html
```

Report the result:

```
✓ 文章已成功发布到微信草稿箱！
Draft ID: {media_id}

查看草稿: https://mp.weixin.qq.com → 素材管理 → 草稿箱
```

## Resources

- **Default cover image**: `assets/default_cover.png` (900x500, solid black)
- **AI conversion prompt**: `references/AI_CONVERTER_PROMPT.md`
- **Publisher script**: `scripts/publisher.py`
- **Image uploader**: `scripts/image_uploader.py`
- **Config example**: `config.json.example`
