# Advanced Tracker Setting

해당 페이지는 Background monitoring 중 advanced tracker mode를 사용하기 위한 설정 방법을 정리한 페이지입니다.

## Awareness API

- Advanced Tracker는 Awareness API를 통해 효과적으로 사용자의 위치 확인함
- Awareness API는 Google Play Service를 제공하는 API이며, 여러가지 센서를 통해 Applicaition이 사용자의 상황(ex. 걷고있음, 이어폰을 연결함 등)을 인지할 수 있도록 제공하는 API
- Awareness API는 Android System Framework을 이용하여  효율적으로 배터리 소모량을 관리함 
- **참고사항**: Android System Framework에서 App의 배터리 소모를 관리 하므로 App의 배터리 소모량이 확인되지 않음
- 하루 한도 사용량(Quota) (아래표 참조)

	| Queries | Quota |
	|:--|--|
	| Queries per day | 8,640,000 |
	| Queries per 100 seconds per user | 1000|
- **하루 한도 사용량이 초과하더라도 Adavanced Tracker 동작에는 지장이 없음 (사용량 초과시 Tracker 모드와 동일하게 동작)**
- Awareness API를 사용하려면 **API key 등록**이 필요함
- 참고: [Google Awareness API](https://developers.google.com/awareness/)

### Get an API Key
- [API Key 가져오기](https://developers.google.com/awareness/android-api/get-a-key#get_an_api_key_from_the_console_name) 페이지로  이동하여 아래의 그림 'GET A KEY' 버튼을 눌러 API KEY를 발급

![get a key](https://storage.googleapis.com/loplat-storage/public/get_a_key.png)

### API Key 추가
- 발급 받은 API Key를 아래의 샘플코드와 같이 YOUR_API_KEY란에 API key를 입력하여 AndroidManifest에 추가
```xml
<application> 
  ... 
  <meta-data  
	  android:name="com.google.android.awareness.API_KEY"  
	  android:value="YOUR_API_KEY"/>  
</application>
```