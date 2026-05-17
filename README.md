# Claude Dangerous Command Hook

A pre-tool-use hook for Claude Code that blocks dangerous bash commands before execution.

## 🚀 Installation (2 commands)

```bash
mkdir -p ~/.claude/hooks && curl -sL https://raw.githubusercontent.com/LZG3530606141/claude-dangerous-command-hook/main/pre_tool_use.py -o ~/.claude/hooks/pre_tool_use.py && chmod +x ~/.claude/hooks/pre_tool_use.py
```

Or manually:
```bash
cp pre_tool_use.py ~/.claude/hooks/pre_tool_use.py
chmod +x ~/.claude/hooks/pre_tool_use.py
```

## 🛡️ Blocked Commands

| Severity | Pattern | Example |
|----------|---------|---------|
| CRITICAL | `rm -rf` | `rm -rf /` |
| CRITICAL | `DROP TABLE` | `DROP TABLE users` |
| CRITICAL | `TRUNCATE` | `TRUNCATE TABLE data` |
| CRITICAL | `DELETE FROM` (no WHERE) | `DELETE FROM users` |
| CRITICAL | `mkfs.*` | `mkfs.ext4 /dev/sda` |
| CRITICAL | Shell fork bomb | `:(){:|:&};:` |
| HIGH | `git push --force` | `git push --force origin main` |
| HIGH | `dd of=/dev/*` | `dd if=/dev/zero of=/dev/sda` |

## 📝 Logging

All blocked attempts are logged to `~/.claude/hooks/blocked.log`:

```json
{
  "timestamp": "2026-05-18T01:50:00.000000",
  "command": "rm -rf /tmp/test",
  "pattern": "rm -rf",
  "severity": "CRITICAL",
  "message": "Blocked rm -rf command",
  "project_path": "/home/user/project"
}
```

## ✅ Acceptance Criteria

- [x] Blocks `rm -rf`, `DROP TABLE`, `git push --force`, `TRUNCATE`, `DELETE FROM` without WHERE
- [x] Logs to `~/.claude/hooks/blocked.log` with timestamp, command, project path
- [x] Displays clear message explaining why blocked
- [x] Does not interfere with normal commands
- [x] Installation in 2 commands or fewer
- [x] Follows Claude Code hooks format

## 🧪 Testing

```bash
# Test blocking
echo '{"tool_name":"bash","tool_input":{"command":"rm -rf /tmp"}}' | python3 pre_tool_use.py

# Test allowing
echo '{"tool_name":"bash","tool_input":{"command":"ls -la"}}' | python3 pre_tool_use.py
```

## 📄 License

MIT License

## 🔗 Bounty

Submitted for: https://github.com/claude-builders-bounty/claude-builders-bounty/issues/3

**Disclosure:** This is a bounty submission for $100.
