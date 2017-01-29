# 개요

LINE Bot 에서 메시지를 보낼 수 있도록 wrapping 하는 모듈

# Functions

## getBasicExpress ()

라인봇에서 전송 가능한 이모티콘을 랜덤으로 콜백 합니다.

## getBasicCallback(text);

- Text를 라인봇에서 전송 가능하도록 wrapping 합니다.
- 일반 텍스트를 라인봇을 통해서 전송하고자 할 경우 사용합니다.


## getStickerSet (sticker_message);

스티커 패키지와 스티커가 등록된 것인지를 확인하는 모듈

### Input

입력하는 메시지는 아래와 같습니다.

```{json}

{ type: 'sticker',
  id: '5572110273337',
  stickerId: '12720519',
  packageId: '1315121'
}

```
### Output

등록된 스티커의 경우 아래와 같은 데이터를 콜백합니다.

```{json}
{"type":"bar",
  "parameters":{
    "metrics":["ga:users","ga:newUsers"],
    "dimensions":"ga:date",
    "start-date":"1daysAgo",
    "end-date":"today"
  }
}
```

등록되지 않은 스티커의 경우, `null`을 콜백합니다.

## getPlot(paths)

- 생성된 Plot을 라인봇을 통해서 전송할 수 있도록 wrapping 한 `json` 객체를 콜백합니다.

### Input

path: 파일이 저장된 위치 (예: /public/figure/5572373708751.png)

### Output

- Thumbnail 파일(5572373708751-thumb.png) 을 추가로 생성하고,
- 두개의 파일을 json 객채로 만들어서 콜백합니다.

```{json}
[{
  "type": "image",
  "originalContentUrl": baseurl + path.parse(paths).base,
  "previewImageUrl": baseurl + path.parse(versions[0].path).base
}];
```

## delPlot(id)

`ID`로 전달된 값에 대한 이미지 파일과 썸네일 파일을 삭제합니다.
