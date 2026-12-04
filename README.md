# 共享制样中心的样品舱监护和跨仪器转交

## 现场资料

lots 规定父板与可分的样件量。cabins 的 door 和 scale 为物理来件，scan 才能对应样杯。transfers 的 scheduled 是预约，taken 表示出舱，consumed 表示检测消耗，maxExposure 为用途可接受的合成累计秒。

taken 标记实验室接到的具体杯，首次离开合格气氛由舱端门磁、重量或读头推断，其时刻可能早于接杯。处在可证气氛内暂停累计，重新拿出需保留以前的时长。

## 终端联调

使用 Node.js 24。现场资料为合成数据，多个本机设备进程可用不同的 JSON 来件运行。默认端口由系统分配，启动时输出 port，可在资料路径后另传端口。

    node tools/device.mjs inputs.json
    npm test

以 GET /feed 读取来件，stream 是文件的顶层数组名。offset 表示已读条数，limit 表示本页上限，本机返回 stream、records、next、end。重复读取同一偏移会得到相同来件，偏移不代表业务时刻或设备序号。

向 POST /inbox 发送包含 id、payload 的 JSON 对象，可看到程序原样记录所收到的来件，并返回 HTTP 202 和同一 id。收讫只证明报文进入设备端，业务动作与外部物证由对应的来件确认。

## 交班合成来件

handover-scenario.json 与原记录分别使用。before 按数组到达顺序接收，branches 给共用前序之后可分别回放的现场结果，单次只选一组。仪器运行额度只在一个窗口实际执行一次。I2 交付的观察范围较短，须经申请方确认。杯只在实际合格入舱时暂停暴露，已用样件不能再次上台。
