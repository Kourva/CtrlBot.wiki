# 〽️ Stats
Use the Stats command to retrieve statistics for the group, including total messages, total media, top members, and more.
```python
stats_command: List[str] = [
    "stats", "статистика", "امار"
]
```

# 🗣 Mention
The Mention command allows mentioning the top 50 members (at most) in the group.
```python
mention_command: List[str] = [
    "mention", "tag", "упомянуть", "تگ"
]
```

# 🗑 Delete
The Delete command can be used to remove a message if the command is replied to a specific message.
```python
delete_command: List[str] = [
    "delete", "убрать", "حذف"
]
```

# 📚 Language
Admins can use the Language command to set the language of the group. Supported languages include English, Russian, and Persian.
```python
language_command: List[str] = [
    "language", "язык", "زبان"
]
```

# 📎 Link
Retrieve an invite link for the chat using the Link command. The bot supports three types of invite 
+ Basic Invite: Simple invite link with no 
+ Solo Invite: Invite link for a single 
+ Approval Invite: Requires admin approval to join.
```python
link_command: List[str] = [
    "link", "ссылка", "لینک"
]
```

**Previous page**: [Pin and unPin Commands](https://github.com/Kourva/CtrlBot/wiki/Pin-and-unPin-Commands) **|** **Next page**: [VIP & Admin Management Commands](https://github.com/Kourva/CtrlBot/wiki/VIP--&-Admin-Management-Commands)