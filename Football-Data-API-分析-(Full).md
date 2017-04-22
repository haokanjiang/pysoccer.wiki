# 声明

以下所有 API 均由 `football-data.org` 提供，本人(Ray Yu)通过官网合法获取。若被告知需停止共享与使用，本人会及时删除此页面与整个项目。  
请您暸解相关情况，并遵守有关协议。


# Headers

```
headers = { 'X-Auth-Token': token}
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
    "_links": {
        "fixtures": {
            "href": "http://api.football-data.org/v1/competitions/424/fixtures"
        },
        "leagueTable": {
            "href": "http://api.football-data.org/v1/competitions/424/leagueTable"
        },
        "self": {
            "href": "http://api.football-data.org/v1/competitions/424"
        },
        "teams": {
            "href": "http://api.football-data.org/v1/competitions/424/teams"
        }
    },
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
  - _links: 联赛相关API URL
    - fixtures: 赛程
    - leagueTable: 排名
    - self: 本API URL
    - teams: 球队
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
    "_links": {
        "fixtures": {
            "href": "http://api.football-data.org/v1/competitions/424/fixtures"
        },
        "leagueTable": {
            "href": "http://api.football-data.org/v1/competitions/424/leagueTable"
        },
        "self": {
            "href": "http://api.football-data.org/v1/competitions/424"
        },
        "teams": {
            "href": "http://api.football-data.org/v1/competitions/424/teams"
        }
    },
    "caption": "European Championships France 2016",
    "currentMatchday": 7,
    "id": 424,
    "lastUpdated": "2016-07-10T21:32:20Z",
    "league": "EC",
    "numberOfGames": 51,
    "numberOfMatchdays": 7,
    "numberOfTeams": 24,
    "year": "2016"
}
```

- 分析:
  - _links: 联赛相关API URL
    - fixtures: 赛程
    - leagueTable: 排名
    - self: 本API URL
    - teams: 球队
  - caption: 联赛标题
  - currentMatchday: 当前比赛日
  - id: 联赛唯一标识符
  - lastUpdated: 最近更新时间
  - league: 简称
  - numberOfGames: 比赛场次总数
  - numberOfMatchdays: 比赛日总数
  - numberOfTeams: 球队总数
  - year: 赛季开始时间

## 表1.1 欧洲联赛中英对照表

|序号|联赛全名|中文|联赛简称|中文|小组赛|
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

> 注意: English National League 在国内没有统一的简称，`英全联`是我与[崔扬也][cui-yang-ye]讨论之后得出比较合适的简称。
  ?: 无排名数据

# Team

## Team 1

列出当前联赛下的所有球队。

- URL: `http://api.football-data.org/v1/competitions/{id}/teams`
- id: 联赛序号
- 响应实例:

```
{
    "_links": {
        "competition": {
            "href": "http://api.football-data.org/v1/competitions/436"
        },
        "self": {
            "href": "http://api.football-data.org/v1/competitions/436/teams"
        }
    },
    "count": 20,
    "teams": [
        {
            "_links": {
                "fixtures": {
                    "href": "http://api.football-data.org/v1/teams/84/fixtures"
                },
                "players": {
                    "href": "http://api.football-data.org/v1/teams/84/players"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/teams/84"
                }
            },
            "code": "MAL",
            "crestUrl": "http://upload.wikimedia.org/wikipedia/de/e/e8/FC_Málaga.svg",
            "name": "Málaga CF",
            "shortName": "Málaga",
            "squadMarketValue": "70,200,000 €"
        },
        ...
        ...
    ]
}  
```

- 分析:
  - _links: 联赛相关API URL
    - competition: 联赛信息
      - href: API URL
    - self: 本 API URL
      - href: API URL
  - count: 球队总数
  - teams: 球队
    - _links:
      - fixtures: 赛程
        - href: API URL
      - players: 球员
        - href: API URL
      - self: 球队
        - href: API URL
    - code: 球队缩写
    - crestUrl: 队徽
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
    "_links": {
        "fixtures": {
            "href": "http://api.football-data.org/v1/teams/81/fixtures"
        },
        "players": {
            "href": "http://api.football-data.org/v1/teams/81/players"
        },
        "self": {
            "href": "http://api.football-data.org/v1/teams/81"
        }
    },
    "code": "FCB",
    "crestUrl": "http://upload.wikimedia.org/wikipedia/de/a/aa/Fc_barcelona.svg",
    "name": "FC Barcelona",
    "shortName": "Barcelona",
    "squadMarketValue": "741,500,000 €"
}
```
- 分析:
  - _links: 球队相关API URL
    - fixtures: 赛程
      - href: API URL
    - players: 球员
      - href: API URL
    - self: 球队
      - href: API URL
  - code: 球队代号
  - crestUrl: 队徽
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
    "_links": {
        "self": {
            "href": "http://api.football-data.org/v1/teams/81/players"
        },
        "team": {
            "href": "http://api.football-data.org/v1/teams/81"
        }
    },
    "count": 21,
    "players": [
        {
            "contractUntil": "2021-06-30",
            "dateOfBirth": "1993-07-20",
            "jerseyNumber": 19,
            "marketValue": "16,000,000 €",
            "name": "Lucas Digne",
            "nationality": "France",
            "position": "Left-Back"
        },
        ...
        ...
    ]
}
```
- 分析:
  - _links: 球队相关API URL
    - self: 球员
      - href: API URL
    - team: 球队
      - href: API URL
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
    "_links": {
        "competition": {
            "href": "http://api.football-data.org/v1/competitions/436"
        },
        "self": {
            "href": "http://api.football-data.org/v1/competitions/436/leagueTable/?matchday=32"
        }
    },
    "leagueCaption": "Primera Division 2016/17",
    "matchday": 32,
    "standing": [
        {
            "_links": {
                "team": {
                    "href": "http://api.football-data.org/v1/teams/86"
                }
            },
            "away": {
                "draws": 2,
                "goals": 39,
                "goalsAgainst": 16,
                "losses": 2,
                "wins": 10
            },
            "crestURI": "http://upload.wikimedia.org/wikipedia/de/3/3f/Real_Madrid_Logo.svg",
            "draws": 6,
            "goalDifference": 48,
            "goals": 79,
            "goalsAgainst": 31,
            "home": {
                "draws": 4,
                "goals": 40,
                "goalsAgainst": 15,
                "losses": 0,
                "wins": 12
            },
            "losses": 2,
            "playedGames": 30,
            "points": 72,
            "position": 1,
            "teamName": "Real Madrid CF",
            "wins": 22
        },
        ...
        ...
    ]
}
```

- 分析:
  - _links: 联赛相关API URL
    - competition: 联赛
      - href: API URL
    - self: 当前比赛日的球队排名
      - href: API URL
  - leagueCaption: 联赛标题
  - matchday: 当前比赛日
  - standing: 当前球队排名
    - _links: 球队相关API URL
      - team: 球队
        - href: API URL
    - away: 客场
      - draws: 平局次数
      - goals: 进球
      - goalsAgainst: 失球
      - looses: 败场
      - wins: 胜场
    - home: 主场
      - draws: 平局次数
      - goals: 进球
      - goalsAgainst: 失球
      - looses: 败场
      - wins: 胜场
    - crestURI: 队徽
    - draws: 平局次数
    - goalDifference: 净胜球
    - goals: 进球
    - goalsAgainst: 失球
    - losses: 败场
    - playedGames: 场次
    - points: 积分
    - position: 排名
    - teamName: 球队名

> 注意: 部分低等级球赛（比如英全连）中的 team 可能为 null, crestURI 可能为空。可根据 teamId 找到对应的队名。

> 注意: 欧冠和欧洲杯暂无完整版数据。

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
    "_links": {
        "competition": {
            "href": "http://api.football-data.org/v1/competitions/436"
        },
        "self": {
            "href": "http://api.football-data.org/v1/competitions/436/fixtures"
        }
    },
    "count": 380,
    "fixtures": [
        {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/79"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/436"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/84"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/154041"
                }
            },
            "awayTeamName": "CA Osasuna",
            "date": "2016-08-19T18:45:00Z",
            "homeTeamName": "Málaga CF",
            "matchday": 1,
            "odds": {
                "awayWin": 4.8,
                "draw": 3.6,
                "homeWin": 1.72
            },
            "result": {
                "goalsAwayTeam": 1,
                "goalsHomeTeam": 1,
                "halfTime": {
                    "goalsAwayTeam": 0,
                    "goalsHomeTeam": 0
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
  - _links: 联赛相关API URL
    - competition: 联赛
      - href: API URL
    - self: 赛程
      - href: API URL
  - count: 比赛总数
  - fixtures: 赛程
    - _links: 赛程相关API URL
      - awayTeam: 客场球队
        - href: API URL
      - competition: 联赛
        - href: API URL
      - homeTeam: 主场球队
        - href: API URL
      - self: 本场比赛信息
        - href: API URL
    - awayTeamName: 客队
    - date: 时间
    - homeTeamName: 主队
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

## Fixture 2

列出指定联赛下的所有赛程。（多个）

缺省为未来七天所有联赛的赛程。

- URL: `http://api.football-data.org/v1/fixtures`
- 可选参数:
  - timeFrame=/p|n[1-9]{1,2}/
    - p6: 过去6天
    - n6: 未来6天
  - league=leagueCode
    - leagueCode: 表1.1中的联盟
    - 分隔符:  `,`
- 响应实例:

```
{
    "count": 10,
    "fixtures": [
        {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/275"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/436"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/77"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/153726"
                }
            },
            "awayTeamName": "UD Las Palmas",
            "date": "2017-04-14T18:45:00Z",
            "homeTeamName": "Athletic Club",
            "matchday": 32,
            "odds": {
                "awayWin": 5.8,
                "draw": 3.6,
                "homeWin": 1.65
            },
            "result": {
                "goalsAwayTeam": null,
                "goalsHomeTeam": null
            },
            "status": "TIMED"
        },
        ...
        ...
    ],
    "timeFrameEnd": "2017-04-20",
    "timeFrameStart": "2017-04-14"
}
```

- 分析:
  - _links: 联赛相关API URL
    - competition: 联赛
      - href: API URL
    - self: 赛程
      - href: API URL
  - count: 比赛总数
  - fixtures: 赛程
    - _links: 赛程相关API URL
      - awayTeam: 客场球队
        - href: API URL
      - competition: 联赛
        - href: API URL
      - homeTeam: 主场球队
        - href: API URL
      - self: 本场比赛信息
        - href: API URL
    - awayTeamName: 客队
    - date: 时间
    - homeTeamName: 主队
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
        "_links": {
            "awayTeam": {
                "href": "http://api.football-data.org/v1/teams/79"
            },
            "competition": {
                "href": "http://api.football-data.org/v1/competitions/436"
            },
            "homeTeam": {
                "href": "http://api.football-data.org/v1/teams/84"
            },
            "self": {
                "href": "http://api.football-data.org/v1/fixtures/154041"
            }
        },
        "awayTeamName": "CA Osasuna",
        "date": "2016-08-19T18:45:00Z",
        "homeTeamName": "Málaga CF",
        "matchday": 1,
        "odds": {
            "awayWin": 4.8,
            "draw": 3.6,
            "homeWin": 1.72
        },
        "result": {
            "goalsAwayTeam": 1,
            "goalsHomeTeam": 1,
            "halfTime": {
                "goalsAwayTeam": 0,
                "goalsHomeTeam": 0
            }
        },
        "status": "FINISHED"
    },
    "head2head": {
        "awayTeamWins": 3,
        "count": 10,
        "draws": 5,
        "fixtures": [
            {
                "_links": {
                    "awayTeam": {
                        "href": "http://api.football-data.org/v1/teams/84"
                    },
                    "competition": {
                        "href": "http://api.football-data.org/v1/competitions/436"
                    },
                    "homeTeam": {
                        "href": "http://api.football-data.org/v1/teams/79"
                    },
                    "self": {
                        "href": "http://api.football-data.org/v1/fixtures/153852"
                    }
                },
                "awayTeamName": "Málaga CF",
                "date": "2017-01-27T19:45:00Z",
                "homeTeamName": "CA Osasuna",
                "matchday": 20,
                "odds": {
                    "awayWin": 2.25,
                    "draw": 3.3,
                    "homeWin": 3.2
                },
                "result": {
                    "goalsAwayTeam": 1,
                    "goalsHomeTeam": 1,
                    "halfTime": {
                        "goalsAwayTeam": 0,
                        "goalsHomeTeam": 0
                    }
                },
                "status": "FINISHED"
            },
            ...
            ...
        ],
        "homeTeamWins": 2,
        "lastAwayWinAwayTeam": {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/79"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/344"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/84"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/132792"
                }
            },
            "awayTeamName": "CA Osasuna",
            "date": "2013-10-03T22:00:00Z",
            "homeTeamName": "Málaga CF",
            "matchday": 8,
            "odds": null,
            "result": {
                "goalsAwayTeam": 1,
                "goalsHomeTeam": 0
            },
            "status": null
        },
        "lastHomeWinHomeTeam": {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/79"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/302"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/84"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/129447"
                }
            },
            "awayTeamName": "CA Osasuna",
            "date": "2013-04-13T20:00:00Z",
            "homeTeamName": "Málaga CF",
            "matchday": 31,
            "odds": null,
            "result": {
                "goalsAwayTeam": 0,
                "goalsHomeTeam": 1
            },
            "status": null
        },
        "lastWinAwayTeam": {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/79"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/344"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/84"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/132792"
                }
            },
            "awayTeamName": "CA Osasuna",
            "date": "2013-10-03T22:00:00Z",
            "homeTeamName": "Málaga CF",
            "matchday": 8,
            "odds": null,
            "result": {
                "goalsAwayTeam": 1,
                "goalsHomeTeam": 0
            },
            "status": null
        },
        "lastWinHomeTeam": {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/84"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/344"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/79"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/132754"
                }
            },
            "awayTeamName": "Málaga CF",
            "date": "2014-03-10T19:00:00Z",
            "homeTeamName": "CA Osasuna",
            "matchday": 27,
            "odds": null,
            "result": {
                "goalsAwayTeam": 2,
                "goalsHomeTeam": 0
            },
            "status": null
        },
        "timeFrameEnd": "2017-01-27",
        "timeFrameStart": "2010-10-24"
    }
}
```

- 分析:
  - fixture: 赛程
    - _links: 赛程相关API URL
      - awayTeam: 客场球队
        - href: API URL
      - competition: 联赛
        - href: API URL
      - homeTeam: 主场球队
        - href: API URL
      - self: 本场比赛信息
        - href: API URL
    - awayTeamName: 客队
    - date: 时间
    - homeTeamName: 主队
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
  - head2head
    - awayTeamWins: 客队胜场
    - homeTeamWins: 主队胜场
    - count: 比赛数
    - draws: 平局数
    - fixtures: 比赛
      - _links: 赛程相关API URL
        - awayTeam: 客场球队
          - href: API URL
        - competition: 联赛
          - href: API URL
        - homeTeam: 主场球队
          - href: API URL
        - self: 本场比赛信息
          - href: API URL
      - awayTeamName: 客队
      - date: 时间
      - homeTeamName: 主队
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
    - lastAwayWinAwayTeam: 上上场客队赢主队的比赛(个人猜测，如有不对请指正。正在发邮件问原作者中...)
      - _links: 赛程相关API URL
        - awayTeam: 客场球队
          - href: API URL
        - competition: 联赛
          - href: API URL
        - homeTeam: 主场球队
          - href: API URL
        - self: 本场比赛信息
          - href: API URL
      - awayTeamName: 客队
      - date: 时间
      - homeTeamName: 主队
      - matchday: 比赛日
      - odds: 胜率
        - awayWin: 客队赢
        - draw: 平局
        - homeWin: 主队赢
      - result: 结果
        - goalsAwayTeam: 客队进球
        - goalsHomeTeam: 主队进球
      - status: 比赛状态
    - lastHomeWinHomeTeam: 上上场主队赢客队的比赛(个人猜测，如有不对请指正。正在发邮件问原作者中...)
      - _links: 赛程相关API URL
        - awayTeam: 客场球队
          - href: API URL
        - competition: 联赛
          - href: API URL
        - homeTeam: 主场球队
          - href: API URL
        - self: 本场比赛信息
          - href: API URL
      - awayTeamName: 客队
      - date: 时间
      - homeTeamName: 主队
      - matchday: 比赛日
      - odds: 胜率
        - awayWin: 客队赢
        - draw: 平局
        - homeWin: 主队赢
      - result: 结果
        - goalsAwayTeam: 客队进球
        - goalsHomeTeam: 主队进球
      - status: 比赛状态
    - lastWinAwayTeam: 上场客队赢主队的比赛
      - _links: 赛程相关API URL
        - awayTeam: 客场球队
          - href: API URL
        - competition: 联赛
          - href: API URL
        - homeTeam: 主场球队
          - href: API URL
        - self: 本场比赛信息
          - href: API URL
      - awayTeamName: 客队
      - date: 时间
      - homeTeamName: 主队
      - matchday: 比赛日
      - odds: 胜率
        - awayWin: 客队赢
        - draw: 平局
        - homeWin: 主队赢
      - result: 结果
        - goalsAwayTeam: 客队进球
        - goalsHomeTeam: 主队进球
      - status: 比赛状态
    - lastWinHomeTeam: 上场主队赢客队的比赛
      - _links: 赛程相关API URL
        - awayTeam: 客场球队
          - href: API URL
        - competition: 联赛
          - href: API URL
        - homeTeam: 主场球队
          - href: API URL
        - self: 本场比赛信息
          - href: API URL
      - awayTeamName: 客队
      - date: 时间
      - homeTeamName: 主队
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
    "_links": {
        "self": {
            "href": "http://api.football-data.org/v1/teams/81/fixtures"
        },
        "team": {
            "href": "http://api.football-data.org/v1/teams/81"
        }
    },
    "count": 48,
    "fixtures": [
        {
            "_links": {
                "awayTeam": {
                    "href": "http://api.football-data.org/v1/teams/90"
                },
                "competition": {
                    "href": "http://api.football-data.org/v1/competitions/436"
                },
                "homeTeam": {
                    "href": "http://api.football-data.org/v1/teams/81"
                },
                "self": {
                    "href": "http://api.football-data.org/v1/fixtures/154037"
                }
            },
            "awayTeamName": "Real Betis",
            "date": "2016-08-20T16:15:00Z",
            "homeTeamName": "FC Barcelona",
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
  - _links: 赛程相关API URL
    - self: 赛程
      - href: API URL
    - team: 球队
      - href: API URL
  - count: 比赛总数
  - fixtures: 赛程
    - _links: 赛程相关API URL
      - awayTeam: 客场球队
        - href: API URL
      - competition: 联赛
        - href: API URL
      - homeTeam: 主场球队
        - href: API URL
      - self: 本场比赛信息
        - href: API URL
    - awayTeamName: 客队
    - date: 时间
    - homeTeamName: 主队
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
