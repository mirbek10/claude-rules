# claude-rules-designe

Мои глобальные правила для Claude Code. Файл `CLAUDE.md` подключается как `~/.claude/CLAUDE.md` и действует во всех проектах на компьютере.

## Установка на новом компьютере

Проще всего написать в Claude Code:

> Склонируй https://github.com/mirbek10/claude-rules в ~/claude-rules и сделай ссылку ~/.claude/CLAUDE.md на ~/claude-rules/CLAUDE.md

Или вручную.

**macOS / Linux:**

```bash
git clone https://github.com/mirbek10/claude-rules ~/claude-rules
mkdir -p ~/.claude
ln -sf ~/claude-rules/CLAUDE.md ~/.claude/CLAUDE.md
```

**Windows (cmd от администратора):**

```
git clone https://github.com/mirbek10/claude-rules %USERPROFILE%\claude-rules
mklink %USERPROFILE%\.claude\CLAUDE.md %USERPROFILE%\claude-rules\CLAUDE.md
```

Если `~/.claude/CLAUDE.md` уже существует, сначала перенесите его содержимое сюда, потом удалите файл и сделайте ссылку.

## Обновление правил

Правьте `CLAUDE.md`, затем `git push`. На других компьютерах выполните `git pull` в `~/claude-rules`, и новые правила подхватятся в следующей сессии Claude Code.
