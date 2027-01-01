# <img src="./kan.png" width="64" height="64" align="middle" alt="勘"> chime · 提示音

一轮任务跑完、回复**写进记录**之后，在宿主机上响一声。

不是「模型开始说话就响」，也不是「对方收到了」。它监听的是 `channel/reply` —— 回复已落盘那个事件，所以长任务会有声音，快速问答不会。**别把它当送达回执用**：写进记录不等于消息送到了别人手上。

## 怎么装

```sh
git clone https://github.com/SSSSmallSlimeSmile/whalelife-plugin-chime plugins/chime
```

仓库根目录就是插件目录（`plugin.yaml` 和 `index.ts` 在这一层）。放好后重启宿主，插件页里会出现「提示音」。

## 装之前

- **平台**：Windows 用 `SoundPlayer` / WPF `MediaPlayer`；Linux 按 `paplay` → `aplay` → `ffplay` → `mpv` 的顺序挑 PATH 里有的来放（wav 与 mp3 都行，mp3 先试 `ffplay`）。一个都没有时插件照样加载，`chime_test` 会说「没找到可用的播放器」。
- 不需要 Python、不需要网络。
- 得有一个能出声的默认输出设备。

**默认输出设备是空的，它就不响，而且不报错。** 这是这个插件最常踩的坑：命令退出码 0、日志有记录，就是没声音。先确认系统右下角那个喇叭能放出音来，再用页面上的「测试」按钮确认。

## 配置

```json
{
  "enabled": true,
  "sound_path": "",
  "wav_path": "",
  "min_seconds": 8,
  "cooldown_seconds": 3,
  "channels": [],
  "log": ""
}
```

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关 |
| `sound_path` | 插件自带 `sounds/` 目录 | **优先用它。** 可以是单个音频文件，也可以是目录——是目录时每次随机抽一个，不会连着放同一段 |
| `wav_path` | 插件自带 `sounds/chime-01.wav` | `sound_path` 没填或读不到时的回退，只能单个文件 |
| `min_seconds` | `8` | 这一轮耗时超过多少秒才响。设成 0 就是每轮都响。计时从你这句话落盘开始，到回复写进记录为止 |
| `cooldown_seconds` | `3` | 两次响之间至少隔多少秒，防连响 |
| `channels` | `[]` | 空 = 所有通道都响；填了就只在这些通道响，比如 `["web"]` |
| `log` | 插件 `data/chime.log` | 播放记录写哪个文件，空则不写 |

支持 wav（`SoundPlayer`）和 mp3（`WPF MediaPlayer`）。mp3 的时长是按文件头算的，VBR 的文件可能提前截断——**建议用 wav**。

## 休眠

插件声明了 `hibernation: true`，并订阅了 `channel/message` / `channel/reply` 两条可唤醒事件：闲置 5 分钟就睡，有消息时自己醒。

睡着时内存是空的，所以「这一轮从什么时候开始」这张表落在 `data/starts.json` 里——`channel/message` 时写一条，`channel/reply` 取出来算耗时再删掉。不落盘的话，一轮超过 5 分钟会在中间睡着，醒来算不出 elapsed，那一声就不响（本机 6075 次播放里有 658 次 elapsed ≥ 300 秒，约 11%）。

`min_seconds`、冷却与各种开关照旧；落到磁盘的只有起点表（不含内容）。

## 多实例

同一台机器上装两份 WhaleLife（比如日常版和纯净版），两边的提示音**互不排队**：

- 占用闸放在各自的 `data/chime.guard`，不共用临时目录
- 冷却在各自进程里算，一边响了不影响另一边
- 两台都对着同一个默认输出设备，声音会各响各的，可能叠在一起——这是对的，别指望它们互相礼让

## 放音怎么放

音效路径**不拼进命令行**。插件在自己的 `data/` 下写一个固定的 `play.ps1`，然后把路径、时长、模式（`wav` / `mp3` / `beep`）作为参数递过去，用 `-File` 执行。

这样文件名里有空格、引号、中文都不会出事；以前是直接拼进 `-Command` 字符串的，路径里一个单引号就能把命令截断。

## 页面

`/plugins/chime/`，所有字段都能在页面上改，底部有个「测试」按钮，点一下立刻放一次。

测试会等播放进程退出，所以能分清两种情况：

- **已播放** —— 进程正常结束，声音真的交出去了
- **已交给播放器，但播放器报错** —— 进程起了、退出码非零，页面上会带出 PowerShell 的原话（比如文件不见了、解码失败）

不会再有「只看进程起没起来就算成功」这种假阳性。

## 工具

`chime_test` —— 不给参数，立刻放一次，返回播放结果。**不参与回合判定**，就是纯测试通道。

编长任务时想确认「到底会不会响」，用这个比自己等一轮快。

## 已知短板

- **音频通道依赖系统默认输出设备。** 设备一换（插耳机、HDMI 接管），可能就静音了，而它不会报错
- **mp3 比 wav 脆弱。** 走 `MediaPlayer`，靠估算时长等待，能转 wav 就转
- **只在一台 Windows 机器上验证过。** 没有在第二台机器、也没在别的 Windows 版本上跑过；Linux 侧只在 WSL（Ubuntu 24.04）验到「找到播放器并 spawn」这一层（容器里没声卡，aplay 报 ALSA 打不开）
- **长音频会占住通道。** 超过十秒的那一声会把后面的提示音全挡掉。切成每段 1～4 秒的独立短音放进目录随机播

## 许可

MIT，见 [LICENSE](LICENSE)。自带音效同为 MIT，由 `tools/make-sounds.mjs` 生成。
