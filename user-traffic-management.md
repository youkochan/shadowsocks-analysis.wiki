in manager mode, now you can use keyword "limit" to limit the max traffic of a port, for example:

```
{
    "server": "::",
    "port_password": {
        "6000" : "123456",
        "6001" : "123456"
    },
    "port_limit": {
        "6000" : 1024
    },
    "timeout": 300,
    "method": "aes-256-cfb"
}
```

It means that the user of port 6000 can only use 1024 MB in a day.

