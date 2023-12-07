# RTB 프로토콜 지원 범위

IDEATE SSP는 IAB OpenRTB API 2.5 규격에 기반한 IDEATE SSP RTB 프로토콜을 통해 RTB 입찰 요청과 응답을 처리하고 있으며, 다른 버전도 일부 지원하고 있습니다. IDEATE SSP
RTB API는 OpenRTB API 프로토콜 전체 범위를 지원하지는 않기에 이 문서에 포함되지 않은 내용은 지원이 보장되지 않으며, OpenRTB API 와 IDEATE RTB API에서 차이가 있을 시
IDEATE RTB API 를 우선합니다. 지원 프로토콜의 범위는 여러 상황에 따라 변경될 수 있습니다.

IAB는 온라인 마케팅 표준화 등을 진행하는 협회로 RTB 표준화를 위한 가이드 문서를 제공하고 있습니다.
필요 시 아래 링크에서 OpenRTB API 문서 확인이 가능합니다.

- [IAB OpenRTB API 2.5](https://iabtechlab.com/standards/openrtb/)
- [IAB OpenRTB Dynamic Native Ads API 1.2](https://iabtechlab.com/standards/openrtb-native/)
- [IAB Video Ad Serving Template(VAST) 3.0](https://iabtechlab.com/standards/vast/)

# 시작 하기

## 사전 준비 사항

1. 연동을 위해선 IDEATE 콘솔에서 발급 혹은 IDEATE 관리자에게 발급 받은 키가 필요합니다.
2. `Xcode 14.1` 버전 혹은 그 이상이 필요합니다.
3. 타겟 버전이 `11.0` 혹은 그 이상이어야 합니다.

## ADCore SDK 추가하기

### Swift Package Manager

1. Xcode 메뉴의 File > Add Packages...를 선택합니다.
2. 팝업되는 확인창에서 검색창에 아래의 GitHub의 링크를 입력합니다.
    ```html
    https://github.com/id8-io/adcore-ios-sdk
    ```
3. 사용하실 ADCore SDK 버전 혹은 **Up to Next Major Version** 선택합니다.

추가가 완료되면 Xcode에서 자동으로 패키지를 다운로드하기 시작합니다.

Swift Package Manager에 대해서 자세한 사항은 Apple의 [Adding package dependencies to your app](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app)을 참고 하시기 바랍니다.


### CocoaPods

프로젝트의 `Podfile`에 아래의 pod을 target에 추가합니다.

```ruby
pod 'AdCore-SDK', git: "https://github.com/id8-io/adcore-ios-sdk.git", :branch => 'stable'
```

터미널에서 아래의 명령어를 실행합니다.

```sh
pod install --repo-update
```

CocoaPods의 사용 방법 등 자세한 사항은 [공식 문서](https://guides.cocoapods.org/using/using-cocoapods)를 확인해주세요


## 설정하기

### Info.plist 업데이트
**관리자 콘솔에서 발급 혹은 IDEATE 관리자에게 전달 받은 `publisher`, `media` 키가 필요합니다.**

`publisher`키는 IADPublisherIdentifier로 입력합니다.
`media`키는 IADApplicationIdentifier로 입력합니다.

```xml
...
<key>IADPublisherIdentifier</key>
<string>i8-adc-pub-126412831823-45789723847</string>
<key>IADApplicationIdentifier</key>
<string>i8-adc-app-1239070457-92812739813</string>
...
```

다음 단계는 ADCore iOS SDK 사용법을 확인해주세요.

----
상기 연동 가이드 관련해서 문의 사항이 있으실 경우 [dv@id8.co.kr](mailto:dv@id8.co.kr)로 연락 주시길 바랍니다.