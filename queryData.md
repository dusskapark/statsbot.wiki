# 개요

쿼리를 GA에 요청해서 데이터 및 Plot 을 콜백하는 모듈 입니다.

# function

## getChart(ID, Query)

`Rserv`에서 차트를 생성하는 모듈

# Received data

- API.AI 를 통해서 `json` 타입의 데이터를 전달받음 
- 전달받은 데이터를 파싱해서 Request query 를 만듦

```{json}
{
  "id": "170a3fc2-1596-4e0e-adf6-55a68b41991e",
  "timestamp": "2017-01-03T14:42:13.473Z",
  "result": {
    "source": "agent",
    "resolvedQuery": "Let me know how the page views and new users by pages have changed in the last month.",
    "action": "request",
    "actionIncomplete": false,
    "parameters": {
      "metrics": ["ga:pageViews", "ga:newUsers"],
      "dimensions": ["ga:pagePath", "ga:pageTitle"],
      "start-date": "30daysAgo",
      "end-date": "today",
      "max-length": 10
    },
    "contexts": [
      {
        "name": "request",
        "parameters": {
          "metrics.original": ["page views", "new users"],
          "metrics": ["ga:pageViews", "ga:newUsers"],
          "dimensions": ["ga:pagePath", "ga:pageTitle"],
          "dimensions.original": ["by pages"],
          "dateRange":"30daysAgo",
          "dateRange.original":"the last month"
        },
        "lifespan": 5
      }
    ],
    "metadata": {
      "intentId": "51ee06e9-9ff5-428b-aafd-733bbd7e9978",
      "webhookUsed": "false",
      "intentName": "request"
    },
    "fulfillment": {
      "speech": "Let me know how the page views and new users by pages have changed in the last month",
      "messages": [
        {
          "type": 0,
          "speech": "Let me know how the page views and new users by pages have changed in the last month"
        }
      ]
    },
    "score": 1
  },
  "status": {
    "code": 200,
    "errorType": "success"
  },
  "sessionId": "0723d23f-88e0-49f8-adb3-2034a1612f81"
}

```


### input

* **message.id**
  - 메시지별 ID 값을 전달합니다.
  - 해당 값은 이후 파일명으로 사용됩니다. (예: `5572373708751.png`)
* **Query**
  - Google analytics 를 조회하는 쿼리를 전달합니다.
  - `Core Reporting API`를 활용해서 GA 데이터 쿼리를 조회해서 데이터를 획득합니다.

> Reference: https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_details


```{json}
{
  'metrics': ['ga:metrics1', 'ga:metrics2', 'ga:metrics3'],
  'dimensions': ['ga:dimensions1', 'ga:dimensions2', 'ga:dimensions3'],
  'start-date': '7daysAgo',
  'end-date': 'today',
  'sort': '-ga:metrics1',
  'max-results': 10,
  'filters': 'ga:pagePath=~/ch_[-a-z0-9]+[.]html$';
}
```


# Query Parameters Summary

- 보다 상세한 Parameters 는 [Google developers guide ]https://developers.google.com/analytics/devguides/reporting/core/v3/reference#q_summary)를 참고합니다.
- 본 페이지에서는 꼭 필요한 내용을 간단하게 한글로 번역해서 정리합니다.


| Name                 | Value     | Required | Summary                                  |Samples|
| -------------------- | --------- | -------- | ---------------------------------------- |-----|
| `ids`                | `string`  | **yes**  | 사용자가 호출하는 GA 데이터의 페이지 ID |`101234567`                              |
| `start-date`         | `string`  | **yes**  | 데이터 조회를 시작하는 날짜 |`YYYY-MM-DD` 또는 상대 날짜 (예: `today`, `yesterday`, or `NdaysAgo` |
| `end-date`           | `string`  | **yes**  | 데이터 조회를 마치는 날짜 |`YYYY-MM-DD` 또는 상대 날짜 (예: `today`, `yesterday`, or `NdaysAgo` | as `YYYY-MM-DD`, or as a relative date (e.g., `today`, `yesterday`, or `NdaysAgo` where `N` is a positive integer). |
| `metrics`            | `string`, `array`  | **yes**  | 콤마로 구분된 ga:metrics |`['ga:pageViews', 'ga:uniquePageviews']`|
| `dimensions`         | `string`, `array`  | no       | 콤마로 구분된 ga:dimensions|`['ga:pagePath', 'ga:referralPath']`|
| `sort`               | `string`, `array`  | no       | res 데이터를 정렬하는 기준, 콤마로 구분된 dimensions and metrics | `-ga:uniquePageviews`|
| `filters`            | `string`  | no       | Res 데이터의 필터링 옵션|`ga:pagePath=~/ch_[-a-z0-9]+[.]html$`|
| `segment`            | `string`  | no       | 고객 세그먼트 조회 옵션  |`-`|
| `samplingLevel`      | `string`  | no       | 샘플링 레벨 |`DEFAULT`, `FASTER` `HIGHER_PRECISION`|
| `include-empty-rows` | `boolean` | no       | 공백이 데이터를 넣을지 말지? Default는 `true`|`true`|
| `start-index`        | `integer` | no       | 리턴 받는 데이터의 row의 시작번호 |`1`|
| `max-results`        | `integer` | no       | 리턴 받는 데이터의 최대 row 숫자 |`500`|
| `output`             | `string`  | no       | 리턴 받는 데이터의 타입. Default는 `json` |`json`,  `dataTable`|
