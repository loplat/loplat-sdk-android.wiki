# loplat SDK API (For Android)

Welcome to the loplat sdk  wiki!

## 현재위치 확인하기

- 현재 사용자의 현재 위치를 확인하고자 할 때 사용됩니다.

### API
	Plengi.getInstance(Context context).refreshPlace()  

|Parameter | Type | Description
|----------|------|-----------|
|context|Context||

### Response
* Loplat 서버로 부터 받은 위치 정보값은 PlengiEventLiestener 를 통해 받을 수 있습니다.  

    |Parameter | Event Type | Description| 
    |---------|------|-------|  
    |PLACE | PlengiResponse.ResposeType | |

* 위치정보 획득시, 전달되는 위치 정보값은 다음과 같습니다.
* **참고** 

   **1. SDK 1.7.5 이하 버전은 장소id는 loplatid(서버에 학습된 장소 id), placeid 둘 다 전달되며,  1.7.6 이상 버전 부터 장소 id는 loplatid로 통합되어 전달 됩니다.**

   **2. SDK 1.8.6부터 장소 인식시 인식된 장소 결과에 따라 area(상권정보), complex(복합몰) 정보가 추가로 전달됩니다. 상권만 인식 된 경우에는 place 정보가 null로 넘어가니 코드 작성시 주의 부탁드립니다.**

   **3. SDK 1.8.6부터 lat_est, lng_est 항목은 삭제 되었습니다.**

* 장소 인식 결과 (Place)


	| Parameter | Data Type|Response Class | Description |
	|-------|-----|------|-----|
	| loplatid |long| PlengiResponse.Place | 장소 id |
	| name |String| PlengiResponse.Place | 장소 이름 |
	| tags | String| PlengiResponse.Place | 장소와 관련된 태그 |
	| lat | double| PlengiResponse.Place | 장소 위도 |
	| lng | double| PlengiResponse.Place | 장소 경도 |
	| floor | int| PlengiResponse.Place | 장소 층 정보 |
	| category | String| PlengiResponse.Place | 장소 유형 |
	| accuracy |  float| PlengiResponse.Place | 장소 인식 정확도 |
	| threshold | float| PlengiResponse.Place | 장소 인식 허용치 |
	| ~~lat_est~~ | ~~double~~| ~~PlengiResponse.Place~~ | ~~장소 위도 (추정)~~ |
	| ~~lng_est~~ | ~~double~~| ~~PlengiResponse.Place~~ | ~~장소 경도 (추정)~~ |
	| client_code | String| PlengiResponse.Place | Client code |

	* accuracy > threshold: 현재 위치 내에 있는 경우  
	* 그 외에 경우: 현재 위치 근처에 있는 경우  


* 상권 정보 결과 (Area)
       
  |Parameter|Data Type|Response Class|Description|
  |------|-------|-------|-------|
  | id | long | PlengiResponse.Area | 상권 ID |
  | name | String | PlengiResponse.Area | 상권 지역명 |
  | tag | String | PlengiResponse.Area | 상권 위치 [도, 시 단위 ex) 서울, 경기도, 인천] |
  | lat | double | PlengiResponse.Area | 위도|
  | lng | double | PlengiResponse.Area | 경도|

  * 위도 및 경도는 아래의 조건으로 결과가 전달됩니다.
     1. 장소 인식 결과값이 있다면 -> 인식된 장소 위도/ 경도
     2. 장소 인식 결과값이 없으면 -> device의 위도/경도

* 복합몰 정보 (complex)

  |Parameter|Data Type|Response Class|Description|
  |------|-------|-------|-------|
  | id | long | PlengiResponse.Complex | Complex ID |
  | name | String | PlengiResponse.Complex | 복합물 이름 |
  | branch_name | String | PlengiResponse.Complex | 지점명 |
  | category | String | PlengiResponse.Complex | 카테고리 명|
  | category_code | String | PlengiResponse.Complex | 카테고리 코드|


* 위치 정보 획득 실패 혹은 Client 인증 실패시 error 메세지가 전달 됩니다.  

	|Parameter|Event Type|Description|
	|------------|----------|-------|
	|ERROR_CLOUD_ACCESS|PlengiResponse.Result| - |

	* Error Message

	|Value|Parameter|Data Type|Description| 
	|----|----|----|-----|
	|Not Allowed Client|errorReason|String| Cleint 인증 실패|
	|Location Acquisition Fail|errorReason|String|위치 정보 획득 실패|
	
	

	
### Sample Code
```java
	public class LoplatPlengiListener implements PlengiListener {

    @Override
    public void listen(PlengiResponse response) {
        System.out.println("LoplatPlengiListener: " + response.type);

	    // handle cloud access error
	    if(response.result == PlengiResponse.Result.ERROR_CLOUD_ACCESS) {
            String errorReason = response.errorReason;

            //broadcasting a message to your application
            return;
        }

        // get location information from loplat server (refreshPlace())
        if(response.type == PlengiResponse.ResponseType.PLACE) {
			String name = response.place.name;  // detected place name
            String tags = response.place.tags;
            double lat = response.place.lat;    // detected place location (latitude)
            double lng = response.place.lng;    // detected place location (longitude)
            int floor = response.place.floor;   // detected place's floor info
            String client_code = response.place.client_code;    // client_code
			float accuracy = response.place.accuracy;
	        float threshold = response.place.threshold;

	         String placeinfo = name + ": " + tags + ", " + floor + ", " +String.format("%.3f", accuracy) + "/" + String.format("%.3f", threshold);

             if(accuracy > threshold) {
                // device is within the detected place
                placeinfo += " (In)";
             }
             else {
                // device is outside the detected place
                placeinfo += " (Nearby)";

               // in case accuracy is 0.1, actual distance is 40~50M
             }
			 if(client_code != null) {
	            placeinfo += ", client_code: " + client_code;
			 }
	      }
	   }
	}
```

## 현재 사용자 상태 확인하기

- 현재 사용자가 이동(Move) 중인지 매장/장소에 머무르고(Stay) 있는지 확인할 수 있습니다.

### API
	Plengi.getInstance(Context context).getCurrentPlacestatus()

|Parameter|Type|Description|
|-----------|-----------|---------|
| cotext | Context | |

### Response
- 현재 사용자의 상태 정보는 PlengiResponse.Placestatus class 형태로 전달 됩니다.

|Parameter|Data Type|Response Class|Description|
|-----------|-----------|---------|--------|
| STAY| int |PlengiResponse.PlaceStatus| 현재 사용자가 어느 한 장소에 머무르고 있는 경우|
| MOVE | int |PlengiResponse.PlaceStatus| 현재 사용자가 움직이고 있는 경우|		


## 현재 장소 정보 가져오기

- 현재 사용자가 머무르고 있는 매장/장소 정보를 확인 수 있습니다.

### API
	Plengi.getInstance(Context context).getCurrentPlaceInfo()

|Parameter|Type|Description|
|-----------|-----------|---------|
| cotext | Context | |


### Response
- 현재 매장/장소 정보는 PlengiResponse.Place class형태로 전달 됩니다.

|Response Class|Description|
|-----------|-----------|
|PlengiResponse.Place| |


* 전달되는 위치 정보값은 다음과 같습니다.

	| Parameter | Data Type|Response Class | Description |
	|-------|-----|------|-----|
	| placeid | long| PlengiResponse.Place | 장소 id |
	| name |String| PlengiResponse.Place | 장소 이름 |
	| tags | String| PlengiResponse.Place | 장소와 관련되 태그 |
	| lat | double| PlengiResponse.Place | 장소 위도 |
	| lng | double| PlengiResponse.Place | 장소 경도 |
	| floor | int| PlengiResponse.Place | 장소 층 정보 |
	| category | String| PlengiResponse.Place | 장소 유형 |
	| accuracy |  float| PlengiResponse.Place | 장소 인식 정확도 |
	| client_code | String| PlengiResponse.Place | Client code |
	| loplatid |double| PlengiResponse.Place | (loplat server에 저장 된) 장소 id |

### Sample Code

```java
		@Override
    protected void onResume() {
        super.onResume();
			
		final TextView tv_activity = (TextView) findViewById(R.id.tv_activity);

        int currentPlaceStatus = Plengi.getInstance(this).getCurrentPlaceStatus();

        switch (currentPlaceStatus) {
            case PlengiResponse.PlaceStatus.MOVE:
                //move status 
                
                break;
            case PlengiResponse.PlaceStatus.STAY:
                PlengiResponse.Place currentPlace = Plengi.getInstance(this).getCurrentPlaceInfo();
                if( currentPlace != null )
                {
                     tv_activity.setText("Current Place -> "+currentPlace.name+", "+currentPlace.tags);
                {
                break;
        }
    }

```


	
