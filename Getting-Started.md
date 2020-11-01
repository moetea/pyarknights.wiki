在开始请求和分析 Arknights 之前，您需要定义一个请求上下文，称为 `RequestHime`。该上下文将包含您需要的一切 - 请求 headers，您的帐户 secret 以及一些与 Arknights 客户端相同的其他逻辑。

## 定义上下文 RequestHime

```python
req = RequestHime(10000000, 'your-secret', 6)
```

你需要定义三个必要的参数 - 你的账户 UID、你的账户 secret，和上一次客户端请求时附带的校验码 (`seqnum`)。如果你不知道这个校验码，可以不填写，我们可以自动从服务器返回的错误中修正这个值。

创建了请求上下文 `RequestHime` 之后，你就可以开始干好事了。

## 数据结构

针对游戏的不同数据结构，我们设计了几个基础类方便快速开始开发。

例如，`ArkCharacter` 代表游戏中某一**具体** *干员*。这个 *干员* 具有详细的数据，如精英化等级和潜能、皮肤等。`Player` 代表一个具体的游戏玩家。所有的数据结构都是按照明日方舟服务器 API 设计的，所以所有类都支持直接从JSON中导入。你可以快速通过 `import(json)` 的方式从JSON导入数据，我们也会自动处理类似协战干员这些数据到 pyarknights 的结构，比如将协战干员自动转换为 `ArkCharacter`，以便更直观地进行开发。

## 操作 API 端点

我们封装了一些明日方舟的 API 端点，你可以直接通过 pyarknights 对这些端点进行操作。比如，`gs.py` 这个类封装了 `ak-gs.hypergryph.com:8443` 即“游戏服务器”中的一些端点。目前封装的端点还很少，欢迎 PR 完善。

要想使用这些 API，首先要传入定义好的请求上下文。

```python
req = RequestHime(10000000, 'your-secret', 6)
gameserver = gs(req)
```

然后就可以开始干好事了：

```python
# 查询玩家数据
players = gameserver.searchPlayers([123456,345676,421234])
for player in players:
    # searchPlayers() 返回玩家数据列表，但这些玩家不会自动转换为 Player。
    # 为了更方便开发，可以先将这些玩家导入 Player。
    pl = Player(0).import(player)
    print("UID: {0}, Level: {1}, DisplayName: {2}".format(pl.uid, pl.level, pl.displayname))
```