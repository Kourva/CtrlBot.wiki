# 🔰 AddVIP
AddVIP allows adding a user to the VIP list in the group or supergroup. Users on the VIP list can send media even if the media type is restricted in the group.
```python
addvip_command: List[str] = [
    "add vip", "addvip", "добавить vip", "تنظیم ویژه"
]
```

# 🚫 DelVIP
DelVIP is used to remove a user from the VIP list in the group or supergroup. Users not on the VIP list won't be able to send media if media content is restricted in the group.
```python
delvip_command: List[str] = [
    "del vip", "delvip", "удалить vip", "حذف ویژه"
]
```

# 💎 Promote
Promote elevates a user to bot admin status, granting them access to bot commands similar to other admins.
```python
promote_command: List[str] = [
    "promote", "продвигать", "ترفیع"
]
```

# 📵 Demote
Demote lowers a user from bot admin status, revoking their ability to use bot commands.
```python
demote_command: List[str] = [
    "demote", "понижать в должности", "تنزل"
]
```

**Previous page**: [Statistics and Bot-related Commands](https://github.com/kozyol/CtrlBot/wiki/Statistics-and-Bot%E2%80%90related-Commands)