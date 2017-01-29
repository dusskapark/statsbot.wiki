# 개요

LINE봇에서 받은 메시지(text)를  `api.ai` 를 통해서 json 타입으로 변환하는 모듈

# function

## getQurey(text)

text 로 전달된 데이터를 json 타입으로 변경합니다.

### input

```{json}
{
  "text": "Let me know how the page views and new users by pages have changed in the last month."
}
```

### output

```{json}
{
  "id": "170a3fc2-1596-4e0e-adf6-55a68b41991e",
  "timestamp": "2017-01-03T14:42:13.473Z",
  "result": {
    "source": "agent",
    "resolvedQuery": "Let me know how the page views and new users by pages have changed in the last month.",
    "action": "request",
    "actionIncomplete": false,
    "callback": [{
      "type": "line",
      "parameters": {
        "metrics": ["ga:pageViews", "ga:newUsers"],
        "dimensions": "ga:pagePath",
        "start-date": "30daysAgo",
        "end-date": "yesterday",
        "max-length": 10
      }
    }],
    "contexts": [{
      "type": "line",
      "parameters": {
        "metrics.original": ["page views", "new users"],
        "metrics": ["ga:pageViews", "ga:newUsers"],
        "dimensions": "ga:pagePath",
        "dimensions.original": ["by pages"],
        "dateRange": "30daysAgo",
        "dateRange.original": "the last month"
      },
      "lifespan": 5
    }],
    "metadata": {
      "intentId": "51ee06e9-9ff5-428b-aafd-733bbd7e9978",
      "webhookUsed": "false",
      "intentName": "request"
    },
    "fulfillment": {
      "speech": "Let me know how the page views and new users by pages have changed in the last month",
      "messages": [{
        "type": 0,
        "speech": "Let me know how the page views and new users by pages have changed in the last month"
      }]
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
