# 1688-Shop-Product-Search-API
1688 Shop Product Search API
1688 Shop Product Search API (GitHub Friendly)
✨ A stable, efficient API for fetching all products from specified 1688 shops. Designed for developers, easy to integrate. (中英对照 / Chinese-English)
---

中文 / Chinese

核心介绍

一款专注于1688店铺商品数据获取的技术API，支持标准化调用，返回结构化数据，适配电商选品、数据监控、ERP对接等开发者场景，降低开发成本。

核心功能

- 获取指定1688店铺全部商品

- 分页、价格区间、关键词筛选

- 销量/价格/新品/综合排序

- 返回商品ID、标题、主图、价格等标准字段

- 支持JSON/XML多格式，缓存优化

快速调用（Python示例）

import requests

API_URL = "https://api-gw.onebound.cn/1688/item_search_shop"
params = {
    "key": "your_api_key",
    "secret": "your_api_secret",
    "seller_nick": "your_shop_id",  # 店铺ID/卖家昵称
    "page": 1
}
resp = requests.get(API_URL, params=params)
print(resp.json())

响应数据示例（JSON）

{
  "items": {
    "item": [
      {
        "num_iid": "629206406356",
        "title": "天语欧博信米图手机X27S Mate30 P40 Pro个性简约时尚手机壳批发",
        "pic_url": "https://cbu01.alicdn.com/img/ibank/2020/782/417/21694714287_2101792098.jpg",
        "price": "19.9",
        "detail_url": "https://m.1688.com/offer/629206406356.html"
      },
      {
        "num_iid": "606991177049",
        "title": "大容量10000毫安全新爆款移动电源自带线充电宝礼品厂家直销",
        "pic_url": "https://cbu01.alicdn.com/img/ibank/2019/517/800/12487008715_2101792098.jpg",
        "price": "39.9",
        "detail_url": "https://m.1688.com/offer/606991177049.html"
      }
    ],
    "total_results": "17",
    "page_size": 20,
    "pagecount": 1,
    "page": "1"
  },
  "error": "",
  "error_code": "0000",
  "execution_time": 7.492
}

完整文档

查看全部参数、响应字段、错误码及多语言示例：https://open.onebound.cn/help/api/1688.item_search_shop.html

---

English

Core Introduction

A technical API focused on fetching product data from 1688 shops, supporting standardized calls and structured responses. Suitable for e-commerce product research, data monitoring, ERP integration, and other developer scenarios, reducing development costs.

Core Features

- Fetch all products from specified 1688 shops

- Pagination, price range, keyword filtering

- Sort by sales/price/new arrivals/relevance

- Return standard fields: product ID, title, image, price, etc.

- Support JSON/XML formats, cache optimization

Quick Call (Python Example)

import requests

API_URL = "https://api-gw.onebound.cn/1688/item_search_shop"
params = {
    "key": "your_api_key",
    "secret": "your_api_secret",
    "seller_nick": "your_shop_id",  # Shop ID/seller nick
    "page": 1
}
response = requests.get(API_URL, params=params)
print(response.json())

Response Data Example (JSON)

{
  "items": {
    "item": [
      {
        "num_iid": "629206406356",
        "title": "Tianyu Ouboxin Mitu Phone X27S Mate30 P40 Pro Personalized Simple Fashion Phone Case Wholesale",
        "pic_url": "https://cbu01.alicdn.com/img/ibank/2020/782/417/21694714287_2101792098.jpg",
        "price": "19.9",
        "detail_url": "https://m.1688.com/offer/629206406356.html"
      },
      {
        "num_iid": "606991177049",
        "title": "Large Capacity 10000mAh New Hot Power Bank with Built-in Cable, Gift Direct from Manufacturer",
        "pic_url": "https://cbu01.alicdn.com/img/ibank/2019/517/800/12487008715_2101792098.jpg",
        "price": "39.9",
        "detail_url": "https://m.1688.com/offer/606991177049.html"
      }
    ],
    "total_results": "17",
    "page_size": 20,
    "pagecount": 1,
    "page": "1"
  },
  "error": "",
  "error_code": "0000",
  "execution_time": 7.492
}

Full Documentation

View all parameters, response fields, error codes and multi-language examples: https://open.onebound.cn/help/api/1688.item_search_shop.html

---

💡 GitHub Community Notes

- This is a technical API for developer integration, no commercial spam.

- Compliant with GitHub Community Guidelines.

- If you have questions, feel free to open an Issue. Star/Fork is appreciated! ⭐
