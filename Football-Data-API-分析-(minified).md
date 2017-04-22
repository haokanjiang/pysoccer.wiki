# 声明

以下所有 API 均由 `football-data.org` 提供，本人(Ray Yu)通过官网合法获取。若被告知需停止共享与使用，本人会及时删除此页面与整个项目。  
请您暸解相关情况，并遵守有关协议。


# Headers

```
headers = { 'X-Auth-Token': token, 'X-Response-Control': 'minified' }
```

# Competition

## Competition 1

列出当前所有的欧洲联赛。

- URL: `http://api.football-data.org/v1/competitions`
- 可选参数:
  - season=/\d\d\d\d/
    - 赛季开始年份
- 响应实例:

```
[
    {
        "caption": "European Championships France 2016",
        "currentMatchday": 7,
        "id": 424,
        "lastUpdated": "2016-07-10T21:32:20Z",
        "league": "EC",
        "numberOfGames": 51,
        "numberOfMatchdays": 7,
        "numberOfTeams": 24,
        "year": "2016"
    },
    ...
]
```

- 分析:
  - caption: 联赛标题
  - currentMatchday: 当前比赛日
  - id: 联赛唯一标识符
  - lastUpdated: 最近更新时间
  - league: 简称
  - numberOfGames: 比赛场次总数
  - numberOfMatchdays: 比赛日总数
  - numberOfTeams: 球队总数
  - year: 赛季开始时间

## Competition 2

列出指定联赛的信息。

- URL: `http://api.football-data.org/v1/competitions/{id}`
- 可选参数:
  - id: 联赛序号
- 响应实例:

```
{
    "caption": "Primera Division 2016/17",
    "currentMatchday": 32,
    "id": 436,
    "lastUpdated": "2017-04-13T07:00:11Z",
    "league": "PD",
    "numberOfGames": 380,
    "numberOfMatchdays": 38,
    "numberOfTeams": 20,
    "year": "2016"
}
```

- 分析:
  - caption: 联赛标题
  - currentMatchday: 当前比赛日
  - id: 联赛唯一标识符
  - lastUpdated: 最近更新时间
  - league: 联盟
  - numberOfGames: 比赛场次总数
  - numberOfMatchdays: 比赛日总数
  - numberOfTeams: 球队总数
  - year: 赛季开始时间


## 表1.1 欧洲联赛中英对照表

|序号|联赛全名|中文|联盟|中文|小组赛|
|:--:|:--:|:--:|:--:|:--:|:--:|
|424|European Championships France|欧洲足球锦标赛|EC|欧洲杯|√|
|426|Premier League|英格兰足球超级联赛|PL|英超|×|
|427|Championship|英格兰足球冠军联赛|ELC|英冠|×|
|428|League One|英格兰足球甲级联赛|EL1|英甲|×|
|429|FA-Cup|英格兰足总杯|FAC|足总杯|?|
|430|1. Bundesliga|德国足球甲级联赛|BL1|德甲|×|
|431|2. Bundesliga|德国足球乙级联赛|BL2|德乙|×|
|432|DFB-Pokal|德国足协杯|DFB|德国杯|?|
|433|Eredivisie|荷兰足球甲级联赛|DED|荷甲|×|
|434|Ligue 1|法国足球甲级联赛|FL1|法甲|×|
|435|Ligue 2|法国足球乙级联赛|FL2|法乙|×|
|436|Primera Division|西班牙足球甲级联赛|PD|西甲|×|
|437|Liga Adelante|西班牙足球乙级联赛|SD|西乙|×|
|438|Serie A|意大利足球甲级联赛|SA|意甲|×|
|439|Primeira Liga|葡萄牙足球超级联赛|PPL|葡超|×|
|440|Champions League|欧洲冠军联赛|CL|欧冠|√|
|441|Serie B|意大利足球乙级联赛|SB|意乙|×|
|442|English National League|英格兰足球全国联赛|ENL|英全联|×|
|443|League Two|英格兰足球甲级联赛|EL2|英乙|×|

> 注意: English National League 在国内没有统一的缩写，`英全联`是我与[崔扬也][cui-yang-ye]讨论之后得出比较合适的名字。

> ?: 无排名数据

# Team

## Team 1

列出当前联赛下的所有球队。

- URL: `http://api.football-data.org/v1/competitions/{id}/teams`
- id: 联赛序号
- 响应实例:

```
{
    "count": 20,
    "teams": [
        {
            "crestUrl": "http://upload.wikimedia.org/wikipedia/de/a/aa/Fc_barcelona.svg",
            "id": 81,
            "name": "FC Barcelona",
            "shortName": "Barcelona",
            "squadMarketValue": "741,500,000 €"
        },
        ...
        ...
      ]
}
```

- 分析:
  - count: 球队总数
  - teams: 球队
    - crestUrl: 队徽链接
    - id: 球队序号
    - name: 队名
    - shortName: 队名缩写
    - squadMarketValue: 估值 (€: 欧元)

> 注意: 部分低等级球赛（比如英全连）中的 crestUrl、shortName 和 squadMarketValue 可能为 null。

## Team 2

列出指定球队的信息。

- URL: `http://api.football-data.org/v1/teams/{id}`
- id: 球队序号
- 响应实例:

```
{
    "crestUrl": "http://upload.wikimedia.org/wikipedia/de/a/aa/Fc_barcelona.svg",
    "id": 81,
    "name": "FC Barcelona",
    "shortName": "Barcelona",
    "squadMarketValue": "741,500,000 €"
}
```
- 分析:
  - crestUrl: 队徽链接
  - id: 球队序号
  - name: 队名
  - shortName: 队名缩写
  - squadMarketValue: 估值 (€: 欧元)

> 注意: 部分低等级球赛（比如英全连）中的 crestUrl、shortName 和 squadMarketValue 可能为 null。

# Player

列出指定球队的所有队员。

- URL: `http://api.football-data.org/v1/teams/{id}/players`
- id: 联赛序号
- 响应实例:

```
{
    "count": 21,
    "players": [
        {
            "contractUntil": "2018-06-30",
            "dateOfBirth": "1987-06-24",
            "id": 3429,
            "jerseyNumber": 10,
            "marketValue": "120,000,000 €",
            "name": "Lionel Messi",
            "nationality": "Argentina",
            "position": "Right Wing"
        },
        ...
        ...
      ]
}
```
- 分析:
  - count: 球员数量
  - players: 球员
    - contractUntil: 合约到期时间
    - dateOfBirth: 出生日期
    - id: 球员序号
    - jerseyNumber: 球衣号码
    - marketValue: 市场价格(欧元)
    - name: 姓名
    - nationality: 国籍
    - position: 球队位置


> 注意: 部分低等级球赛（比如英全连）可能无结果。


# LeagueTable

列出指定比赛日下的联赛排名，缺省为当前比赛日。

- URL: `http://api.football-data.org/v1/competitions/{id}/leagueTable`
- id: 联赛序号
- 可选参数: matchday=/\d+/
  - matchday: 比赛日
- 响应实例:

```
{
    "leagueCaption": "Primera Division 2016/17",
    "matchday": 31,
    "standing": [
        {
            "crestURI": "http://upload.wikimedia.org/wikipedia/de/3/3f/Real_Madrid_Logo.svg",
            "goalDifference": 48,
            "goals": 79,
            "goalsAgainst": 31,
            "playedGames": 30,
            "points": 72,
            "rank": 1,
            "team": "Real Madrid",
            "teamId": 86
        },
        ...
        ...
    ]
}
```

- 分析:
  - leagueCaption: 联赛标题
  - matchday: 当前比赛日
  - standing: 当前球队排名
    - crestURI: 队徽
    - goalDifference: 净胜球
    - goals: 进球
    - goalsAgainst: 失球
    - playedGames: 场次
    - points: 积分
    - rank: 排名
    - team: 球队
    - teamId: 球队序号


> 注意: 部分低等级球赛（比如英全连）中的 team 可能为 null, crestURI 可能为空。可根据 teamId 找到对应的队名。

> 注意: 由于欧冠和欧洲杯都是分组比赛，所以与上面的结果有三处不同。

```
1. 属性 `standing` --> `standings`;

2. 属性 `standings` 又包括 `ABCDEF`(欧洲杯) 和 `ABCDEFGH`(欧冠) 两种不同的属性;

3. 每个球队的信息中都增加了一个 `group` 属性。
```

# Fixture

## Fixture 1

列出指定联赛下的所有赛程。（单个）

- URL: `http://api.football-data.org/v1/competitions/{id}/fixtures`
- id: 联赛序号
- 可选参数:
  - timeFrame=/p|n[1-9]{1,2}/
    - p6: 过去6天
    - n6: 未来6天
  - matchday=/\d+/
    - 比赛日
- 响应实例:

```
{
    "count": 10,
    "fixtures": [
        {
            "awayTeamId": 77,
            "awayTeamName": "Athletic Club",
            "competitionId": 436,
            "date": "2017-04-07T18:45:00Z",
            "homeTeamId": 94,
            "homeTeamName": "Villarreal CF",
            "id": 153745,
            "matchday": 31,
            "odds": {
                "awayWin": 3.4,
                "draw": 3.4,
                "homeWin": 2.1
            },
            "result": {
                "goalsAwayTeam": 1,
                "goalsHomeTeam": 3
            },
            "status": "FINISHED"
        },
        ...
        ...
    ]
}
```

- 分析:
  - count: 比赛总数
  - fixtures: 赛程
    - awayTeamId: 客队序号
    - awayTeamName: 客队
    - competitionId: 联赛序号
    - date: 时间
    - homeTeamId: 主队序号
    - homeTeamName: 主队
    - id: 赛程序号
    - matchday: 比赛日
    - odds: 胜率
      - awayWin: 客队赢
      - draw: 平局
      - homeWin: 主队赢
    - result: 结果
      - goalsAwayTeam: 客队进球
      - goalsHomeTeam: 主队进球
    - status: 比赛状态

## Fixture 2

列出指定联赛下的所有赛程。（多个）

缺省为未来七天所有联赛的赛程。

- URL: `http://api.football-data.org/v1/fixtures`
- 可选参数:
  - timeFrame=/p|n[1-9]{1,2}/
    - p6: 过去6天
    - n6: 未来6天
  - league=leagueCode
    - leagueCode: 表1.1中的简称
    - 分隔符:  `,`
- 响应实例:

```
{
    "count": 10,
    "fixtures": [
        {
            "awayTeamId": 77,
            "awayTeamName": "Athletic Club",
            "competitionId": 436,
            "date": "2017-04-07T18:45:00Z",
            "homeTeamId": 94,
            "homeTeamName": "Villarreal CF",
            "id": 153745,
            "matchday": 31,
            "odds": {
                "awayWin": 3.4,
                "draw": 3.4,
                "homeWin": 2.1
            },
            "result": {
                "goalsAwayTeam": 1,
                "goalsHomeTeam": 3
            },
            "status": "FINISHED"
        },
        ...
        ...
      ],
      "timeFrameEnd": "2017-04-20",
      "timeFrameStart": "2017-04-14"
}
```

- 分析:
  - count: 比赛总数
  - fixtures: 赛程
    - awayTeamId: 客队序号
    - awayTeamName: 客队
    - competitionId: 联赛序号
    - date: 时间
    - homeTeamId: 主队序号
    - homeTeamName: 主队
    - id: 赛程序号
    - matchday: 比赛日
    - odds: 胜率
      - awayWin: 客队赢
      - draw: 平局
      - homeWin: 主队赢
    - result: 结果
      - goalsAwayTeam: 客队进球
      - goalsHomeTeam: 主队进球
    - status: 比赛状态
    - timeFrameEnd: 赛程开始时间
    - timeFrameStart: 赛程结束时间


## Fixture 3

列出指定比赛的双方最近比赛情况。（多个）

缺省为未来七天所有联赛的赛程。

- URL: `http://api.football-data.org/v1/fixtures/{id}`
- id: 赛程序号
- 可选参数:
  - head2head=/\d+/
    - 定义要分析的过去双方比赛的数量，缺省为10.
- 响应实例:

```
{
    "fixture": {
        "awayTeamId": 77,
        "awayTeamName": "Athletic Club",
        "competitionId": 436,
        "date": "2017-04-07T18:45:00Z",
        "homeTeamId": 94,
        "homeTeamName": "Villarreal CF",
        "id": 153745,
        "matchday": 31,
        "odds": {
            "awayWin": 3.4,
            "draw": 3.4,
            "homeWin": 2.1
        },
        "result": {
            "goalsAwayTeam": 1,
            "goalsHomeTeam": 3
        },
        "status": "FINISHED"
    },
    "head2head": {
        "awayTeamWins": 3,
        "count": 10,
        "draws": 4,
        "fixtures": [
            ...
            ...
            ],
        "homeTeamWins": 3,
        "lastAwayWinAwayTeam": null,
        "lastHomeWinHomeTeam": {
            ...
        },
        "lastWinAwayTeam": {
            ...
        },
        "lastWinHomeTeam": {
            ...
        },
        "timeFrameEnd": "2017-04-07",
        "timeFrameStart": "2011-09-24"
    }
}

```

- 分析:
  - fixture: 赛程
    - awayTeamId: 客队序号
    - awayTeamName: 客队
    - competitionId: 联赛序号
    - date: 时间
    - homeTeamId: 主队序号
    - homeTeamName: 主队
    - id: 赛程序号
    - matchday: 比赛日
    - odds: 胜率
      - awayWin: 客队赢
      - draw: 平局
      - homeWin: 主队赢
    - result: 结果
      - goalsAwayTeam: 客队进球
      - goalsHomeTeam: 主队进球
    - status: 比赛状态
  - head2head
    - awayTeamWins: 客队胜场
    - homeTeamWins: 主队胜场
    - count: 比赛数
    - draws: 平局数
    - fixtures: 比赛
      - fixture
      - fixture
    - lastAwayWinAwayTeam: 不知道是什么意思
      - fixture
    - lastHomeWinHomeTeam: 不知道是什么意思
      - fixture
    - lastWinAwayTeam: 最近一场客队赢主队的比赛
      - fixture
    - lastWinHomeTeam: 最近一场主队赢客队的比赛
      - fixture
    - timeFrameEnd: 赛程开始时间
    - timeFrameStart: 赛程结束时间

## Fixture 4

列出指定球队的所有赛程。

- URL: `http://api.football-data.org/v1/teams/{id}/fixtures`
- id: 联赛序号
- 可选参数:
  - season=/\d\d\d\d/
    - 赛季
  - timeFrame=/p|n[1-9]{1,2}/
    - p6: 过去6天
    - n6: 未来6天
  - venue=/home|away/
    - home: 主场
    - away: 客场
- 响应实例:

```
{
    "count": 48,
    "fixtures": [
        {
            "awayTeamId": 90,
            "awayTeamName": "Real Betis",
            "competitionId": 436,
            "date": "2016-08-20T16:15:00Z",
            "homeTeamId": 81,
            "homeTeamName": "FC Barcelona",
            "id": 154037,
            "matchday": 1,
            "odds": {
                "awayWin": 34.0,
                "draw": 10.0,
                "homeWin": 1.08
            },
            "result": {
                "goalsAwayTeam": 2,
                "goalsHomeTeam": 6,
                "halfTime": {
                    "goalsAwayTeam": 1,
                    "goalsHomeTeam": 3
                }
            },
            "status": "FINISHED"
        },
        ...
        ...
    ]
}
```

- 分析:
  - count: 比赛总数
  - fixtures: 赛程
    - awayTeamId: 客队序号
    - awayTeamName: 客队
    - competitionId: 联赛序号
    - date: 时间
    - homeTeamId: 主队序号
    - homeTeamName: 主队
    - id: 赛程序号
    - matchday: 比赛日
    - odds: 胜率
      - awayWin: 客队赢
      - draw: 平局
      - homeWin: 主队赢
    - result: 结果
      - goalsAwayTeam: 客队进球
      - goalsHomeTeam: 主队进球
      - halfTime: 半场比分
        - goalsAwayTeam: 客队进球
        - goalsHomeTeam: 主队进球
    - status: 比赛状态


[cui-yang-ye]: https://www.zhihu.com/people/cui-yang-ye
