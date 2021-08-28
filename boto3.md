## What is boto3?
- 알아서 공부

## Document
- https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html

## 혼자 참고할 거 아니면 미리 참고하자
- [client vs resource](https://planbs.tistory.com/entry/boto3resource%EC%99%80-boto3client%EC%9D%98-%EC%B0%A8%EC%9D%B4)
- [boto3 자격증명 순서](https://velog.io/@city7310/boto3%EA%B0%80-%EC%9E%90%EA%B2%A9-%EC%A6%9D%EB%AA%85-%EC%A0%95%EB%B3%B4%EB%A5%BC-%EC%96%BB%EC%96%B4%EB%82%B4%EB%8A%94-%EA%B5%AC%EC%A1%B0)

## Usage
### 설치
`pip install boto3`

### 기본 연결
```python
import boto3

ACCESS_KEY = '...'
SECRET_KEY = '...'
BUCKET_NAME = '...'

# client
client = boto3.client(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

# 확인
client_response = client.list_objects(Bucket=BUCKET_NAME)

# resource
resource = boto3.resource(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

bucket = resource.Bucket(BUCKET_NAME)
```

### 읽기
```python
s3 = boto3.resource(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

bucket = s3.Bucket(BUCKET_NAME)

for obj in bucket.objects.all():
    key = obj.key
    print(key)
```

### 업로드
```python

filename = "car.png"
bucket_name = BUCKET_NAME

s3 = boto3.client(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

# 첫 번째 매개변수 : 로컬에서 올릴 파일이름
# 두 번째 매개변수 : S3 버킷 이름
# 세 번째 매개변수 : 버킷에 저장될 파일 이름
s3.upload_file(filename, bucket_name, filename)
```