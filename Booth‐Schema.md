# 企画情報スキーマ

eg：/assets/booths/clas-j2d.yaml
```clas-j2d.yaml
id: "clas-j2d"
name: "動く射的"
group: "中学2年D組"
description: "\"動く\"射的やってます。ぜひ来てください！"
locateId: "M2D"
locate: "中2D教室"
tag: ["game", "inside"]
keywords: ["射程", "ミニゲーム"]
```

# それぞれのパラメータについて
### booth.id
企画を一意に判別できるID
`[修飾子]-[団体名を表す文字列]`

#### 修飾子:
- `class`: クラス企画
- `grade`: 学年企画
- `club`: クラブ企画
- `volu`: 有志企画

> note:
> 「親父の会」は`volu`
> 「アミューズメント課」は`volu`

#### 団体名を表す文字列
クラスの場合、[m | h][1..3][a..d]
(中学か高校か・学年・クラス名)
(h3*は存在しない)

### booth.name
企画の名前（そのまま表示される）

### booth.group
団体名（そのまま表示される）

### booth.description
簡単な1行紹介（20〜40文字ぐらい・「"」などはエスケープしてくれたら結構・改行禁止）

### booth.locateId・locate
企画場所ID
具体的には、去年のWebsiteの場所IDを用いる（予定）。
[参照](https://github.com/seikosf24/seikosf24.github.io/blob/main/maps/data.js)
```
[
  { locateId: 'G', locate: '運動場' },
  { locateId: 'G1', locate: '運動場G1' },
  { locateId: 'G2', locate: '運動場G2' },
  { locateId: 'G3', locate: '運動場G3' },
  { locateId: 'G4', locate: '運動場G4' },
  { locateId: 'G5', locate: '運動場G5' },
  { locateId: 'G6', locate: '運動場G6' },
  { locateId: 'G7', locate: '運動場G7' },
  { locateId: 'G8', locate: '運動場G8' },
  { locateId: 'G9', locate: '運動場G9' },
  { locateId: 'G10', locate: '運動場10' },
  { locateId: 'G11', locate: '運動場G11' },
  { locateId: 'G12', locate: '運動場G12' },
  { locateId: 'G13', locate: '運動場G13' },
  { locateId: 'G14', locate: '運動場G14' },
  { locateId: 'G15', locate: '運動場G15' },
  { locateId: 'G16', locate: '運動場G16' },
  { locateId: 'G17', locate: '運動場G17' },
  { locateId: 'G18', locate: '運動場G18' },
  { locateId: 'G19', locate: '運動場G19' },
  { locateId: 'G22', locate: '運動場G22' },
  { locateId: 'dining', locate: '食堂' },
  { locateId: 'hoken', locate: '保健室' },
  { locateId: 'tosyo', locate: '図書館' },
  { locateId: 'H1A', locate: '高一A教室' },
  { locateId: 'H1C', locate: '高一C教室' },
  { locateId: 'H1D', locate: '高一D教室' },
  { locateId: 'H1E', locate: '特別第六教室' },
  { locateId: 'M1A', locate: '中一A教室' },
  { locateId: 'M1B', locate: '中一A、B教室' },
  { locateId: 'M1D', locate: '中一D、C教室' },
  { locateId: 'catho', locate: 'カトリックセンター' },
  { locateId: 'AVRoom', locate: '視聴覚室' },
  { locateId: 'TechRoom', locate: '技術室' },
  { locateId: 'juken', locate: '会議室' },     // 会議室が受験相談の企画の場所として使われていた
  { locateId: 'info', locate: '生徒協議会室' },   // 生徒協議会室が本部として使われていた
  { locateId: 'sp1', locate: '放送室前' },
  { locateId: 'H2A', locate: '高二A、B教室' },
  { locateId: 'H2C', locate: '高二C、D教室' },
  { locateId: 'H2E', locate: '高二E教室' },
  { locateId: 'M2A', locate: '中二A教室' },
  { locateId: 'M2B', locate: '中二B教室' },
  { locateId: 'M2C_1', locate: '中二C教室' },
  { locateId: 'M2D', locate: '中二D教室' },
  { locateId: 'M2C_2', locate: '中二C教室' },
  { locateId: 'ScienceLab', locate: '化学実験室' },
  { locateId: 'BiologyLab', locate: '生物実験室' },
  { locateId: 'SRNo3', locate: '特別第三教室' },
  { locateId: 'SRNo4', locate: '特別第四教室' },
  { locateId: 'H3A', locate: '高三A、B教室' },
  { locateId: 'H3C', locate: '高三C教室' },
  { locateId: 'H3D', locate: '高三D教室' },
  { locateId: 'H3E', locate: '特別第五教室' },
  { locateId: 'M3A', locate: '中三A教室' },
  { locateId: 'M3B', locate: '中三B教室' },
  { locateId: 'M3D', locate: '中三C、D教室' },
  { locateId: 'SF41', locate: '四階特別教室' },
  { locateId: 'SNo1', locate: '特別第一教室' },
  { locateId: 'SNo2', locate: '特別第二教室' },
  { locateId: 'Music', locate: '音楽室' },
  { locateId: 'Physics', locate: '物理実験室' },
  { locateId: 'P1', locate: '講堂' /* or '体育館' */ },
  { locateId: 'P2', locate: '第二体育館' }
]
```

### booth.tag
- game（ゲーム企画）
- exhibition（展示企画）
- food（食品企画）
- band(講堂企画)
- cm（CMを提出している企画）
- free（第3回企画書で販売品目が一つもない企画）
- drink（飲み物を販売している企画）
- inside（屋内企画）
- outside（屋外企画）
- student(生徒による企画)
- big(大規模な企画)
- teacher(先生による企画)
- club(クラブ企画)
- class(クラス企画)
- voluntary(有志企画)

### booth.keywords
検索インデックス作成のためのキーワードの配列