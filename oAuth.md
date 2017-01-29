# 개요
- @bot이 호출됐을 때, 해당 source 값(`MID`, `groupID`, `roomID`)을 DB에서 조회합니다.
- 조회 결과, 등록된 source의 경우, `JWT`, `viewID` 값을 리턴합니다.
- 조회 결과가 없는 경우, Google oAuth를 진행합니다.
- oAuth 후, 아래값을 저장합니다.

```{json}
'source': {
  'type': 'user'
  'userId': 'U206d25c2ea6bd87c17655609a1c37cb8'
},
'contents': {
  'jwt': '인증정보',
  'viewID': '선택한 viewID'
}
```



## Sequence



```sequence
사용자 -> lineBot: init
lineBot -> firebaseAuth: source 정보 조회
firebaseAuth-> lineBot: 조회결과: 없음
lineBot-> 사용자: 로그인 url
note left of 사용자: Google Login\n 및 view  선택
사용자 -> firebaseAuth: jwt, source, viewID

```

