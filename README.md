# MYSKME 世界编年史 II

> 狼先生与他的学生们 · 这个世界观的「书」
> 线上：<https://myskme.github.io/myskme-chronicle/>

MYSKME 是英语王老师（狼先生）的原创教学 IP——每个学生是一种拟人动物，性格、技能、台词都对应一种学习态度或人生课题。这个仓库是这套世界观的**正典陈列站**：不是游戏，是把故事、人物和器物摆出来给人看的地方。

视觉上走**纸面书卷风**（米白纸底 + 古金 + 衬线中文），与游戏侧的黑金暗底是两套语言。

## 六个页面

| 页面 | 内容 |
|---|---|
| [`index.html`](https://myskme.github.io/myskme-chronicle/) | **世界编年史 · 故事版**——八章正典故事线 |
| [`wuyue.html`](https://myskme.github.io/myskme-chronicle/wuyue.html) | **《无月》剧情图册 v1.4**——五部 29 篇，15 篇配名场面插图，卷末 33 张典藏卡廊 |
| [`characters.html`](https://myskme.github.io/myskme-chronicle/characters.html) | **正典角色 38 位**——按阵营五组，点卡看详情，可翻典藏版 |
| [`locations.html`](https://myskme.github.io/myskme-chronicle/locations.html) | **正典地点 12 处**——环境主图，四组 |
| [`relics.html`](https://myskme.github.io/myskme-chronicle/relics.html) | **正典信物 29 件 + 六域纹章 6 枚** |
| [`moments.html`](https://myskme.github.io/myskme-chronicle/moments.html) | **正典名场面 19 幕**——五组叙事，每幕配题眼引言与正典注解 |

## 两页是「生成」的，不要手改

| 页面 | 生成器（在 `new code` 私库） | 数据源 |
|---|---|---|
| `wuyue.html` | `无月图册-生成器/genalbum.mjs` | 剧情图册底稿 `.md` + 卡图 + 名场面母版 |
| `characters.html` | `世界站-角色页-生成器/gencharacters.py` | `世界观图鉴素材包/characters.json` |

**为什么**：38 个角色的名/称号/动物/星座/稀有度/台词全部是正典字段，手写必然与正典漂移。改正典 → 重跑生成器即可。
`gencharacters.py` 还有一道保险：**分组漏了谁会直接报错退出**，防新角色悄悄从页面上消失。

其余四页是手写的，可以直接改。

## 资产

```
assets/
├─ cards/     38   标准收藏卡（480w）
├─ cards_sp/  38   典藏版卡面（480w）
├─ portraits/ 30   透明立绘（首页「字变脸」揭晓用）
├─ scenes/    12   正典地点环境图
├─ relics/    29   器物图（256 透明）
├─ crests/     6   六域纹章
└─ moments/   19   名场面
```

母版（未压缩）全部归档在 `new code` 私库的 `assets/` 下，网页只放派生版本。

## 两条排版经验

1. **游戏里的图标搬到纸面上要加暗展柜底衬**。器物图、纹章都是给暗底画的，直接摆在米白纸上会糊成一团。`relics.html` 的 `.vitrine`（近黑径向 + 金边）就是干这个的。
2. **弱网优先**。主要读者在国内，图一律出派生版（不用母版）、`loading="lazy"`。`index.html` 与 `wuyue.html` 体积偏大是因为图片内嵌为 data URI（单文件可离线分发），新页面一律走外链图片。

## 与作品总目的关系

本站在 [作品总目](https://myskme.github.io/myskme-hub/) 里是一张卡，带六条副链接（图册/地点/信物/名场面/角色）。
**在 `build_hub.py` 里加副链接时，务必同时补老访客的 localStorage 回填**——否则已经访问过的人永远刷不出新链接。

## 正典裁定

设定冲突一律以**实体收藏卡卡面**为最高基准（已印刷不可改）。
正典底稿与校验器在 `new code` 私库：`世界观图鉴素材包/MYSKME-角色大宝典.md`、`characters.json`、`canon-check.mjs`。

---

MYSKME = **Make Yourself Special & Kind**
