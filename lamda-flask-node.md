date : 21.09.15.

# 람다-플라스크-노드 연동
- 확인해야 되는 부분은 크게 2 가지
    1. 람다-플라스크 연동
        - S3에 새로운 JSON 파일 업로드 되었을 때 flask에서 신뢰도에 따라 2차 검증 진행 정상적으로 작동하는지
        
    2. 플라스크-노드 연동
        - 2차 검증 진행 후 노드에서 정상적으로 데이터 전송하는지
        - 해당 데이터가 정상적으로 저장되는지

### 상황 설명 
- 테스트 데이터 (test.json)
```
{
    "info": {
        "parkingLotIndex": 1,
        "section": "B1",
        "type": "parking",
        "imgUrl": "carImg/20210802000000.jpg",
        "createdAt": "2021-09-15 15:00:00"
    },
    "data": [
        {
            "location": "A1",
            "inOut": "in",
            "carNum": "12가3456",
            "electric": 0,
            "disabled": 0,
            "credit": 0.3
        }
    ]
}
```
- 확인해야될 부분은 `info.imgUrl`, `data[i].credit`, `info.section`, `data[i].location`
    - `info.imgUrl` : 실제 이미지는 '08머0240', 1차 인식 과정에서는 '12가3456'으로 잘못 인식된 상황

       ![image](https://parking-management-s3.s3.ap-northeast-2.amazonaws.com/carImg/20210802000000.jpg)

    - `data[i].credit` : 임계값 0.5보다 낮은 상황 -> 2차 검증 진행
    - `info.section`, `data[i].location` : B1A1 
        - B1A1은 전기차 주차 구역으로 설정되어 있고 `data[i].electric`의 값은 0 으로 전기차 주차 구역에 부정주차인 상황

### 람다-플라스크-노드 연동이 성공인 경우
- [ ] 새롭게 업로드된 데이터 `test.json'에 대해서 람다에서 플라스크로 전송
- [ ] 플라스크에서 'test.json'을 잘 읽어와서 2차 검증 진행
- [ ] 2차 검증이 된 데이터를 노드로 전송
- [ ] 노드에서는 해당 정보를 DynamoDB에 저장
- [ ] 해당 정보를 확인 후 부정주차가 확인된 경우 부정주차 리스트에 추가

### 테스트
#### 1. S3 업로드(실제는 Jetson에서 진행, 현재는 수동 업로드)

<img src="https://user-images.githubusercontent.com/59307414/133415166-e10b09bf-8aee-49cb-a7b1-fdd77cff3b48.gif"
width="130%">

#### 2. 람다 요청 확인

<img src="https://user-images.githubusercontent.com/59307414/133415176-188a13b8-c39d-4bed-bfad-099aa30c389d.gif"
width="130%">

- [x] 새롭게 업로드된 데이터 `test.json'에 대해서 람다에서 플라스크로 전송

#### 3. DynamoDB 확인
- 정상적으로 플라스크-노드가 연동됐다면 2차 검증 진행된 데이터가 DynamoDB에서 저장 (차량 번호 12가3456 -> 08머0240로 변경되어서 저장)

<img src="https://user-images.githubusercontent.com/59307414/133415178-614ef03e-5ab9-48e8-b8da-bd27789f284a.gif"
width="130%">

- [x] 플라스크에서 'test.json'을 잘 읽어와서 2차 검증 진행
- [x] 2차 검증이 된 데이터를 노드로 전송
- [x] 노드에서는 해당 정보를 DynamoDB에 저장

#### 4. RDS 확인 (부정주차 리스트 정상 저장 여부 확인)

<img src="https://user-images.githubusercontent.com/59307414/133415181-e700149d-04cb-448e-8776-08fd8e68b6be.gif"
width="130%">

- [x] 해당 정보를 확인 후 부정주차가 확인된 경우 부정주차 리스트에 추가