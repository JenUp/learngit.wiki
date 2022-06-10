Welcome to the learngit wiki!
# 测试
## 测试
- test

![](https://github.com/JenUp/pictures/blob/8add0dd94036c8544c8f2eaaa4a230ae034a2ac0/blob.png)

> 2022年6月10日 

## 进程查询

```shell
ps -aux|grep jupyter
```

- ps ：显示当前状态处于处于running的进程

    - ps 为我们提供了进程的⼀次性的查看，它所提供的查看结果并不动态连续的；如果想对进程时间监控，应该⽤ top ⼯具。

    - 如果直接⽤ps命令，会显⽰所有进程的状态，通常结合grep命令查看某进程的状态。 

- grep：表⽰在这些⾥搜索

    - grep （global search regular expression(RE) and print out the line,全⾯搜索正则表达式并把⾏打印出来）

    - ⼀种强⼤的⽂本搜索⼯具，它能使⽤正则表达式搜索⽂本，并把匹配的⾏打印出来。

### 显示所有进程及其状态

```shell
ps aux  
```

### 查询特定程序的进程

```shell
ps aux|grep java
```

-  查到java的进程 。

### ps aux 输出格式

| USER | PID | %CPU |  %MEM | VSZ  | RSS  | TTY  | STAT  | START  | TIME  | COMMAND |
| ---- | --- | ---- | ----- | ---- | ---- | ---- | ----- | ------ | ----- | ------- |

 

![](https://tcs.teambition.net/storage/312i74d580cfd825227393a9ff8421549ae9?Signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJBcHBJRCI6IjU5Mzc3MGZmODM5NjMyMDAyZTAzNThmMSIsIl9hcHBJZCI6IjU5Mzc3MGZmODM5NjMyMDAyZTAzNThmMSIsIl9vcmdhbml6YXRpb25JZCI6IiIsImV4cCI6MTY1NTQzNTg0OCwiaWF0IjoxNjU0ODMxMDQ4LCJyZXNvdXJjZSI6Ii9zdG9yYWdlLzMxMmk3NGQ1ODBjZmQ4MjUyMjczOTNhOWZmODQyMTU0OWFlOSJ9.xd9hxPjILJAjs5g3orIsB72DngIZ2EJUuAbkImjxci8&download=blob.png "")

| 格式      | 含义                                                                                                                                                                                                                      | 例如  |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| USER    | 进程拥有者                                                                                                                                                                                                                   |     |
| PID     | pid                                                                                                                                                                                                                     |     |
| %CPU    | 占⽤的 CPU 使⽤率                                                                                                                                                                                                             |     |
| %MEM    | 占⽤的记忆体使⽤率                                                                                                                                                                                                               |     |
| VSZ     | 占⽤的虚拟记忆体⼤⼩                                                                                                                                                                                                              |     |
| RSS     | 占⽤的记忆体⼤⼩                                                                                                                                                                                                                |     |
| TTY     | 终端的次要装置号码 (minor device number of tty)                                                                                                                                                                                  |     |
| STAT    | 该进程的状态，linux的进程有5种状态：D 不可中断 uninterruptible sleep (usually IO) R 运 ⾏ runnable (on run queue)  S 中 断 sleepingT 停 ⽌ traced or stoppedZ 僵死 a defunct (”zombie”) process 注: 其它状态还包括W(⽆驻留页), <(⾼优先级进程), N(低优先级进程), L(内存锁页).  |     |
| START   | 进程开始时间                                                                                                                                                                                                                  |     |
| TIME    | 执⾏的时间                                                                                                                                                                                                                   |     |
| COMMAND | 所执⾏的指令                                                                                                                                                                                                                  |     |



## 杀死进程

```shell
kill -9 pid
```

