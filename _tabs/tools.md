---
title: 브라우저 툴킷
icon: fas fa-tools
order: 5
---

이 블로그에서 직접 만들어 운영하는 **무설치 브라우저 도구 모음**을 소개합니다.
[브라우저 툴킷](https://j-jun39.github.io/browser-tools/){:target="_blank"} 은 회원가입도, 설치도, 파일 업로드도 없이 브라우저 안에서만 동작하는 4가지 도구입니다.

## 어떤 도구가 있나요

| 도구 | 하는 일 | 이런 때 |
|:--|:--|:--|
| 🖼️ 이미지 변환 | JPG·PNG·WebP, 해상도·품질 조절 | 사진이 5MB라 줄여야 할 때 |
| 📊 JSON ↔ CSV | 양방향 변환, 중첩 펼치기, BOM | API 응답을 엑셀로 열 때 |
| 📝 글자수·바이트 | 공백 포함·제외, UTF-8·EUC-KR | 자기소개서 글자수 제한 |
| 🔍 정규식 테스트 | 매치 하이라이트, 캡처 그룹 | 로그에서 원하는 줄만 뽑을 때 |

## 파일이 서버로 가지 않는 이유

대부분의 온라인 변환 사이트는 파일을 서버로 올린 뒤 변환해서 돌려줍니다. 그 과정에서 사내 문서나 개인 사진이 남의 서버를 거치게 됩니다.
브라우저 툴킷은 브라우저에 이미 들어 있는 기능만 씁니다.

- 이미지는 `Canvas` 의 `toBlob()` 으로 그 자리에서 다시 인코딩합니다.
- JSON·CSV·텍스트는 메모리에서 문자열로 처리하고 `Blob` 으로 내려받습니다.
- 변환 과정에서 파일을 업로드하는 요청을 보내지 않습니다. 브라우저 개발자 도구의 네트워크 탭을 열어 두면 확인할 수 있습니다.

그래서 사내 규정상 외부 업로드가 막혀 있는 환경에서도, 인터넷이 끊긴 상태에서도(페이지를 이미 열어 두었다면) 사용할 수 있습니다.

## 같이 읽으면 좋은 글

- [이미지 포맷·용량 최적화 실전 가이드](https://j-jun39.github.io/browser-tools/guide-image.html){:target="_blank"} — WebP·JPEG·PNG 중 무엇을 고를지, 품질 값과 해상도는 얼마로 둘지
- [JSON·CSV 변환과 엑셀 한글 깨짐·정규식 활용 가이드](https://j-jun39.github.io/browser-tools/guide-data.html){:target="_blank"} — BOM이 왜 필요한지, 중첩 JSON을 표로 펴는 법
- [개인정보처리방침 및 면책조항](https://j-jun39.github.io/browser-tools/privacy.html){:target="_blank"}

## 운영 메모

이 툴킷은 정적 HTML·CSS·JavaScript 로만 만들어 GitHub Pages 에 올려 두었습니다. 서버가 없으니 비용도 0원이고, 처리 속도는 사용하는 기기 성능을 그대로 따릅니다.
기능 제안이나 오류 제보는 [sam9310@naver.com](mailto:sam9310@naver.com) 으로 보내 주세요.
