
## [1. 视频列表（/vod/api）](#1)

名称|说明
---|----
路径|/vod/api
描述|提供参数组合获取视频列表，有分页功能，每页最多12（可在后端自定义）个视频。

可选参数|说明
---|---
main_category	|一级分类
category	|二级分类
year	|年份
region	|地区
search	|搜索字段
page	|页数

返回数据	|说明
---|---
count	|视频总数（不是当前页面显示的数量）
next	|下一页的网址，没有则为null
previous|	上一页的网址，没有则为null
cur_page|	当前页码
num_pages|	页码总数
page_range|	当前页周围的可显示页码范围 [ 1, 2, 3 ]
year	|null
results	|视频列表，视频结构如下：


results字段|值
---|---
id|	唯一ID
title	|标题
image	|封面图片网址路径
category|	所属二级分类
definition|	分辨率
duration|	视频时长（通常为null）
slug	|英文唯一缩写

- [/vod/api](#1.1)
```json
{
    "count": 2,
    "next": null,
    "previous": null,
    "cur_page": 1,
    "num_pages": 1,
    "page_range": [
        1
    ],
    "year": null,
    "results": [
        {
            "id": 171,
            "title": "东方20/39",
            "image": "Error with image url",
            "category": "电视剧",
            "definition": "标清",
            "duration": null,
            "slug": "dong-fang-20-39-1"
        },
        {
            "id": 121,
            "title": "生活大爆炸S11",
            "image": "/media/default/2018/03/14/2f8241c64ca440898cf3e5dc2c62d9b9.jpg.160x90_q85_crop.jpg",
            "category": "爱情片",
            "definition": "标清",
            "duration": null,
            "slug": "sheng-huo-da-bao-zha-s11"
        }
]
}
```
- [/vod/api?main_category=电影](#1.2)
```json
{
    "count": 2,
    "next": null,
    "previous": null,
    "cur_page": 1,
    "num_pages": 1,
    "page_range": [
        1
    ],
    "year": null,
    "results": [
        {
            "id": 111,
            "title": "东方20/39",
            "image": "Error with image url",
            "category": "动作片",
            "definition": "标清",
            "duration": null,
            "slug": "dong-fang-20-39"
        },
        {
            "id": 61,
            "title": "TheFantasticFlyingBooks",
            "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
            "category": "动作片",
            "definition": "标清",
            "duration": null,
            "slug": "360quan-jing-shi-zi-4"
        }
    ]
}
```
- [/vod/api/?main_category=电影&search=东方](#1.3)
```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "cur_page": 1,
    "num_pages": 1,
    "page_range": [
        1
    ],
    "year": null,
    "results": [
        {
            "id": 111,
            "title": "东方20/39",
            "image": "Error with image url",
            "category": "动作片",
            "definition": "标清",
            "duration": null,
            "slug": "dong-fang-20-39"
        }
    ]
}
```


