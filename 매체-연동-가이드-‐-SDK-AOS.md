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
2. `minSdkVersion`은 `19` 혹은 그 이상이어야 합니다. 
3. `compileSdkVersion`은 `33` 혹은 그 이상이어야 합니다.

## ADCore SDK 추가하기

ADcore Android SDK는 Github Package을 이용하여 제공합니다.

1. 프로젝트 레벨의 `build.gradle` 파일에 아래와 같이 추가합니다.

```groovy
repositories {
   ...
   maven {  
      url = uri("https://maven.pkg.github.com/id8-io/adcore-aos-sdk")  
   }
   ...
}
```

2. `app/build.gradle` 파일에 아래와 같이 추가합니다.
```groovy
dependencies {
   ...
   implementation "io.id8:adcore-aos-sdk:x.y.z"
   ...
}
```

3. `AndroidManifest.xml` 파일에 `publisher`, `media` 키를 `<meta-data>` 태그 이용하여 아래와 같이 추가합니다.

`publisher`키는 `io.id8.android.adcore.PUBLISHER_ID`로 입력합니다.
`media`키는 `io.id8.android.adcore.APP_ID`로 입력합니다.

```xml
<manifest>
    <application>
        <meta-data
                android:name="io.id8.android.adcore.PUBLISHER_ID"
                android:value="i8-adc-pub-126412831823-45789723847"/>
        <meta-data
                android:name="io.id8.android.adcore.APP_ID"
                android:value="i8-adc-app-1239070457-92812739813"/>
    </application>
</manifest>
```

다음 단계는 ADCore AOS SDK 사용법을 확인해주세요.

----
상기 연동 가이드 관련해서 문의 사항이 있으실 경우 [dv@id8.co.kr](mailto:dv@id8.co.kr)로 연락 주시길 바랍니다.