# 📌 Pin
Use the Pin command to pin a specific message in the group.
```python
pin_command: List[str] = [
    "pin", "прикрепить", "سنجاق"
]
```

# ✂️ unPin
The unPin command allows unpinning a single message or all messages in the group. If the command is in reply to a message, that specific message will be unpinned. If the command is sent without a reply, all pinned messages will be unpinned.
```python
unpin_command: List[str] = [
    "unpin", "открепить", "حذف سنجاق"
]
```

**Previous page**: [Moderation Commands](https://github.com/Kourva/CtrlBot/wiki/Moderation-Commands) **|** **Next page**: [Statistics and Bot-related Commands](https://github.com/Kourva/CtrlBot/wiki/Statistics-and-Bot%E2%80%90related-Commands)