# M3U8 直播源合集

个人维护的公开直播源合集，收录电视直播与网络电台。所有源均经过筛查验活：同频道多条源聚合在一起、失效的剔除，尽量保证点开能播。

## 文件说明

| 文件 | 内容 |
| --- | --- |
| `museall.m3u` | 全量合集：电视 573 条 ＋ 电台 1,137 条，共 1,710 条；文件头已自带节目单（EPG）地址，导入播放器即可用 |
| `museradio.m3u` | 电台专份：1,137 条，与全量合集中的电台部分完全一致 |
| `epg-all.xml` | 自建合并节目单：汇集多路公开 EPG 源，每日自动更新，覆盖 150 多个频道 |

仓库内其余文件为早年留下的历史文件，仅作存档，不再维护。

## 订阅地址

在播放器里添加远程订阅，粘贴以下地址即可：

- 全量合集：`https://raw.githubusercontent.com/reysc/M3U8/master/museall.m3u`
- 电台专份：`https://raw.githubusercontent.com/reysc/M3U8/master/museradio.m3u`
- 节目单（`museall.m3u` 已在文件头引用，一般无需单独添加）：`https://raw.githubusercontent.com/reysc/M3U8/master/epg-all.xml`

## 分组一览

电视：01#央视、02#卫视、03#上海、04#华语、05#音乐、06#宗教、07#电影、08#轮播、09#外语、10#地方

电台：11-Radio#华语、12-Radio#Music、13-Radio#E、14-Radio#Chicago、15-Radio#宗教、16-Radio#音乐、17-Radio#大陆

## 推荐播放器

- **安卓 / 电视**：[VsTV](https://github.com/vesaaa/vstv)
- **iOS / 苹果全家桶**：[VsTV](https://github.com/vesaaa/vstv)、[APTV](https://github.com/Kimentanm/aptv)

## 维护方式

- 每个源都经多出口实测验活，并区分「真失效」与「地区限制」，避免误杀
- 频道的 `tvg-id` 已对齐 [iptv-org](https://iptv-org.github.io/) 标准 ID（270 个频道），与节目单自动对号；节目单每日自动合并构建并推送更新
- 新源先验活再入库，失效源随日常筛查剔除

## 说明

本合集所有源均来自公开网络收集整理，仅供个人学习交流，版权归原权利方所有；如有侵权，请联系删除。部分源存在地区限制或时效性，不保证长期可用。

*By Muse 自动生成*
