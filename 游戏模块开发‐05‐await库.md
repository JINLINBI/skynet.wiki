await库是异步编程支持库，实现在remix项目文件夹bin/common/utils/await.lua，目前代码仅有800行左右，但已经具备完整功能。它基于基础的网络remote调用搭建，主要用在跨服务器之间通信中实现异步编程，起到简化业务代码的功能。

#### 响应式编程的缺陷
因为网络的缘故，操作数据库或者跨服务器请求的时候，有比较大时延甚至网络故障问题。所以为了当前进程能继续任务而不是阻塞等待网络回包，我们需要拆开函数完成一个任务。
响应式编程是在普通任务中是完全可以胜任的。但是在频繁的服务器交互之间就会显得力不从心。比如会带来代码不好阅读，难以理解的体验。因为请求和响应函数上下文不连续，逻辑会比较跳跃。同时因为上下文为了维护同一个任务，需要在参数上带上不少识别上下文环境使用的附加参数，更进一步减低了代码的可读性。任务里面如果只是简单一次的网络请求，可能问题不会很大，但是如果任务里面需要请求2次甚至更多次网络，那么就会形成“地狱回调”，一环套一环，难以维护。
![游戏模块开发（五）-await库](https://github.com/user-attachments/assets/8da6d8c7-3969-4bbb-94f6-56faeedff2f4)


#### 基于协程的异步编程
因为协程是能暂停的函数，利用协程暂停的时机等待网络数据到达再继续恢复协程成型。协程其实除了能暂停和恢复执行，和普通的函数没有太大区别，其设计初衷就是为了能在程序层面能实现比操作系统进程更加精细的调度。所以从操作系统角度理解，协程和系统进程调度差不多，系统进程的代码也不是连续的在跑，也会被进程挂起切出，然后再继续执行其他进程。
上面就是await库的工作原理。基于一个简单的原理发送网络请求时暂停协程，收到数据时恢复协程。
![游戏模块开发（五）-await库2](https://github.com/user-attachments/assets/5e3ac31c-e53e-4ee5-b12f-60458fb73b8d)

下面是await库的发送数据核心代码，调用Callx系列函数时都会来到这个函数里面。这个函数里面在调用remote.CallFuncHash函数之后，就会调用_SafeYield安全挂起协程。另外还有一个CallEvt函数是基于已有redis和mysql代理的回调封装的，虽然不是await直接操作网络，但是也算是间接等待网络，原理差不多。
```lua
function RawSend(serviceName, options, ...)
    -- 省略参数校验

    -- 如果是call的话，需要等待回调
    local awaitReqId = 0
    if options.isCall then
        local ctx = GetAwaitContext()
        -- 省略代码
        -- 记录协程的上下文
    end
    -- 省略另一种发送网络数据的代码

    -- 发送到inst的call中转函数去
    remote.CallFuncHash(options.funcType,
        options.key,
        options.remoteName,
        options.nodeId,
        awaitReqId or 0,
        serviceName, ...)


    if options.isCall then
        -- 交出执行权
        return _SafeYield()
    end
end
function InvokeCallback(awaitId, ErrCode, ...)
    local ctx = GetAwaitContextByAwaitId(awaitId)
    -- 省略一些校验代码

    ctx.status = CoAwaitStatus.Invoking

    -- 需要先清理超时定时器
    if ctx.timer ~= nil then
        CancelTimer(ctx.timer)
        ctx.timer = nil
    end

    -- 设置状态码，继续执行协程
    LastRetCode = ErrCode
    local runningCo = coroutine.running()
    if runningCo == ctx.co then
        -- 省略CallEvt方式回调处理...
        return
    end
    SafeResume(ctx, ...)
end
```
有些需要特别注意的是，引入await库的时候会在两个服务器打桩两个必要的函数await中转函数和await返回函数。请求数据都是先发送到对端服务器的await中转函数让中转函数代替执行真实的远端s2s函数。这样做的好处是让await库有机会封装远端s2s函数返回值，简化它的参数和返回目的地址管理，也能确保在目标函数异常时能够顺利返回。
还有一些细节，await库发送请求附带了awaitReqId参数，通过网络回包时附带上的awaitReqId识别和恢复相应上下文。回包时远端await中转函数将执行结果打包发送回await返回函数，然后在await返回函数找到对应的上下文协程恢复执行。
最终结果相当于await库在中间做了代理商，远端被调函数其实不知道也不关心被谁调用了，它只用负责好自己的业务就行。

#### await库在调用方的使用
await库的使用比较简单，一般需要用到Call系列函数发起跨服务器调用，Call调用传入远端机器ID（这里和remote一致），调用远端的s2s函数名字和参数。
错误处理：
1. 无异常版本，成功之后会有返回值，失败之后没有参数返回（比如超时，对端异常，网络问题）。
2. 异常版本，成功之后会有返回值，失败之后会触发到异常处理函数（处理函数在await.Run传入）。
```lua
---@help 需要await.Run使用异常回调才能调用
---@param uid any
---@return table socicalData
function AsyncGetRoleSocialInfoByUid(uid)
    await.CheckRunningWithExceptionHandler()
    local suc, data = await.Call(FUNC_CACHEAGENT, "LoadSocialInfo", uid)
    if not suc then
        -- 抛出异常
        local reason = data
        await.RaiseException(nil, "LoadSocialInfo failed: " .. uid .. ", " .. reason)
    end

    return rpc.UnpackData(data)
end
```
上面是异常版本的API编写参考。
所有的await.Call系列函数都需要在await.Run方法参数闭包里面执行，await.Run会构造合适协程执行传入的闭包方法，非await.Run的环境是无法执行Call系列api的，因为不在协程内部做不了暂停。
```lua
-- 好友信息请求
function c2s.FriendList(connIdx, msgBody)
    local role = role_func.GetConnectionRoleAndLogMsg(connIdx, msgBody, "FriendList")
    if not role then return end

    -- 获取好友信息列表
    -- 处理好友列表，查询是否在线
    local uid = role.uid
    local taskName = "FriendList" .. uid
    if await.IsAwaitTaskRunning(taskName) then
        log_info("social FriendList, await task running", uid)
        return SendErrorMessage(connIdx, "FriendList: handling, please wait")
    end

    await.Run(function()
        -- 获取好友列表
        local friendList = social_api.AsyncGetRoleFriendListWithCreation(role)
        social_func.AsyncAttachFriendOnlineInfo(friendList)

        local ret = social_func.FilterFriendList(friendList)
        social_msg.SendFriendList(role, ret)
    end, taskName, SendErrorMessage, connIdx, "FriendList: server internal error")
end
```

#### await库在被调方的使用
await库在被调用端服务器的使用比较简单，如果不涉及再一次的网络请求，那么只需要在进程主入口引入await库并Update定时器就可以了。如果涉及中间人的再一次网络请求的情况，可以使用return await.Run(function() 网络任务代码 end)的结构方式，await库会在任务结束的时候，会将返回值打包发送回调用端，从而实现穿透式的等待返回。
```lua
function s2s.LoadSocialInfo(uid)
    log_info("s2s.LoadSocialInfo", uid)
    if db_common.CheckNotUid(uid) then return false, "invalid uid param" end

    return await.Run(function()
        local key = KeyGenerate("social", uid)
        local _, value = await.CallEvt(db_string.QueryString, key)
        if value then return true, value end

        -- 查询mysql
        local suc, data = await.Call(FUNC_MYSQLAGENT, "MysqlGetSocial", uid)
        if not suc then return false, "server get data failed" end
        if not data then return true, nil end

        -- 缓存redis
        db_string.SaveString(nil, key, data, SOCIAL_EXPIRE_TIME)
        return true, data
    end)
end
```
