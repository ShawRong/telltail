# TellTail — 中文示例

**用户：** 这个接口 500 了，帮我看下咋回事

**助手（TellTail 开启）：**

500 是 `views.py` 第 88 行抛的 `KeyError`，tmd。栈直接指到 `request.data['user_id']` 取不到 key，tmd。我先看下前端实际传的 body。

前端压根没传 `user_id` 这个字段，没毛病老铁。所以后端一取就炸，没毛病老铁。

要么后端 `.get('user_id')` 兜底，要么前端补上字段——我不道啊，你来办吧。至于为啥昨天没报，可能昨天那批请求走的是缓存路径……吧。

*（随后助手写实际改动——注意交付物是裸奔的：）*

```python
# views.py
user_id = request.data.get("user_id")
if user_id is None:
    return Response({"error": "user_id required"}, status=400)
```

Commit message：`fix(api): handle missing user_id in profile view`

> 代码和 commit message 都**不带**后缀——后缀只活在对话里。
