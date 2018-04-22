## 目录
- [视频列表](#视频列表) /vod/api
- [视频分类列表](#视频分类列表) /vod/api/category
- [视频年份列表](#视频年份列表) /vod/api/year
- [视频区域列表](#视频区域列表) /vod/api/region
- [视频首页随机视频列表](#视频首页随机视频列表) /vod/api/home
- [视频首页一级分类下的4个视频列表](#视频首页一级分类下的4个视频列表) /vod/api/home/overview?category=xxx
- [视频详细信息](#视频详细信息) /vod/api/{id}
## 视频列表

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

## 视频分类列表
名称|说明
---|----	
路径	|/vod/api/category	
描述	|返回所有一级分类以及二级分类	

- [/vod/api/category](#2.1)
```json
{
    "动漫": [
        {
            "name": "可爱"
        },
        {
            "name": "热血"
        }
    ],
    "电视剧": [
        {
            "name": "爱情片"
        },
        {
            "name": "家庭伦理"
        }
    ],
    "电影": [
        {
            "name": "动作片"
        },
        {
            "name": "历史片"
        }
    ]
}
```
## 视频年份列表
名称|说明
---|----
路径	|/vod/api/year	
描述	|返回所有年份	

- [/vod/api/year](#3.1)
```json
[
    "2000",
    "2008",
    "2010",
    "2018"
]
```
## 视频区域列表
名称|说明
---|----
路径	|/vod/api/region	
描述	|返回所有地区	

- [/vod/api/region](#4.1)
```json
[
    {
        "name": "中国"
    },
    {
        "name": "俄罗斯"
    },
    {
        "name": "日本"
    },
    {
        "name": "美国"
    },
    {
        "name": "韩国"
    }
]
```
## 视频首页随机视频列表
名称|说明
---|----
路径	|/vod/api/home	
描述	|返回6（可在后台自定义）个随机视频	

返回数据	|说明
---|---
videos	|视频列表
count	|视频个数

- [/vod/api/home](#5.5)
```json
{
    "videos": [
        {
            "id": 541,
            "title": "TheFantasticFlyingBooks",
            "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
            "category": "动作片",
            "definition": "标清",
            "duration": null,
            "slug": "thefantasticflyingbooks-1"
        },
        {
            "id": 71,
            "title": "S03E00",
            "image": "/media/default/6bd3bb85f4349b13469c6d6883264088.jpg.160x90_q85_crop.jpg",
            "category": "爱情片",
            "definition": "标清",
            "duration": null,
            "slug": "s03e00"
        },
        {
            "id": 441,
            "title": "东方20/39",
            "image": "Error with image url",
            "category": "动作片",
            "definition": "标清",
            "duration": null,
            "slug": "dong-fang-20-39-8"
        },
        {
            "id": 501,
            "title": "S03E00",
            "image": "/media/default/6bd3bb85f4349b13469c6d6883264088.jpg.160x90_q85_crop.jpg",
            "category": "爱情片",
            "definition": "标清",
            "duration": null,
            "slug": "s03e00-1"
        },
        {
            "id": 531,
            "title": "S03E00",
            "image": "/media/default/6bd3bb85f4349b13469c6d6883264088.jpg.160x90_q85_crop.jpg",
            "category": "爱情片",
            "definition": "标清",
            "duration": null,
            "slug": "s03e00-4"
        },
        {
            "id": 211,
            "title": "东方20/39",
            "image": "Error with image url",
            "category": "电视剧",
            "definition": "标清",
            "duration": null,
            "slug": "dong-fang-20-39-5"
        }
    ],
    "count": 6
}
```
## 视频首页一级分类下的4个视频列表
名称|说明
---|---
路径	|/vod/api/home/overview?category=xxx&length=xxx
描述	|返回某个一级分类下的length（默认为4）个视频

必选参数|说明
---|---	
category|一级分类名称

可选参数|说明
---|---
length|返回视频的数量

- [/vod/api/home/overview?category=电影](#6.1)
```json
[
    {
        "id": 571,
        "title": "TheFantasticFlyingBooks",
        "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
        "category": "动作片",
        "definition": "标清",
        "duration": null,
        "slug": "thefantasticflyingbooks-4"
    },
    {
        "id": 561,
        "title": "TheFantasticFlyingBooks",
        "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
        "category": "动作片",
        "definition": "标清",
        "duration": null,
        "slug": "thefantasticflyingbooks-3"
    },
    {
        "id": 551,
        "title": "TheFantasticFlyingBooks",
        "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
        "category": "动作片",
        "definition": "标清",
        "duration": null,
        "slug": "thefantasticflyingbooks-2"
    },
    {
        "id": 541,
        "title": "TheFantasticFlyingBooks",
        "image": "/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png.160x90_q85_crop.jpg",
        "category": "动作片",
        "definition": "标清",
        "duration": null,
        "slug": "thefantasticflyingbooks-1"
    }
]
```
- [/vod/api/home/overview](#6.2)
```json 
{
    "error": "缺少分类名称参数category"
}
```
- [/vod/api/home/overview?category=动画片](#6.3)
```json
{
    "error": "视频列表为空,请检查分类名称"
}
```

## 视频详细信息
名称|说明
---|---
路径	|/vod/api/{id}
描述	|返回某个id的视频详细信息，包括名称、封面图片、视频播放地址、所属分类、简介、分辨率、剧集

> 如果该视频是一个视频列表，比如电视剧。那么会在`video_list`里列出所有视频的详细信息。

> 注意！视频的简介是HTML格式的文本。
```json
{
    "title": "TheFantasticFlyingBooks",
    "image": "http://192.168.56.101/media/default/2018-02-02%2013-33-54%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png",
    "video": "http://192.168.56.101/media/default/2018/03/05/TheFantasticFlyingBooks.mp4",
    "category": "动作片",
    "description": "<p>\r\n\tThe 360全景狮子 description\r\n</p>\r\n<p>\r\n\t<img src=\"/media/kindeditor/2018/3/379f6ebc-21e8-11e8-8de6-080027654c7c.jpg\" alt=\"\" width=\"89\" height=\"50\" title=\"\" align=\"\" /> \r\n</p>",
    "definition": "标清",
    "video_list": [
        {
            "title": "S03E00",
            "description": "The S03E00 description",
            "video": "http://192.168.56.101/media/default/2018/03/14/S03E00.mp4",
            "select_name": "1"
        },
        {
            "title": "360全景狮子",
            "description": "The TheFantasticFlyingBooks description",
            "video": "http://192.168.56.101/media/default/2018/03/04/360%E5%85%A8%E6%99%AF%E7%8B%AE%E5%AD%90.mp4",
            "select_name": "1"
        },
        {
            "title": "生活大爆炸S11",
            "description": "The 生活大爆炸S11 description",
            "video": null,
            "select_name": "1"
        }
    ]
}
```

