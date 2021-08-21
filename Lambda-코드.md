```
import boto3
import requests

ACCESS_KEY = {IAM Access Key}
SECRET_KEY = {IAM Secret Key}
BUCKET_NAME = {S3 Bucket Name}
URI = {S3 URI}

resource = boto3.resource(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

bucket = resource.Bucket(BUCKET_NAME)

s3 = boto3.resource(
    's3',
    aws_access_key_id=ACCESS_KEY,
    aws_secret_access_key=SECRET_KEY
)

bucket = s3.Bucket(BUCKET_NAME)

def lambda_handler(event, context):
    print()
    print("< 파일 목록 >")
    
    # PNG 데이터 추출
    for obj in bucket.objects.filter(Prefix = "carImg/"):
        #print('날짜 조회 >>', obj['LastModified'])
        key = obj.key
        if key.endswith(".png"):
            print('PNG 파일 발견 >>', key)
            imgName = key
            imgURL = URI + imgName
    
    # JSON 데이터 추출
    for obj in bucket.objects.filter(Prefix = "carData/"):
        key = obj.key
        if key.endswith('.json'):
            print('JSON 파일 발견 >>', key)
            jsonName = key
            jsonURL = URI + jsonName
            jsonData = bucket.Object(jsonName).get()['Body'].read().decode('utf-8')
    
    print()
    print("< IMG 정보 >")
    print("파일명:", imgName)
    print("파일경로:", imgURL)
    
    print()
    print("< JSON 정보 >")
    print('파일명:', jsonName)
    print("파일경로:", jsonURL)
    print("세부정보:", jsonData)

    # Ec2에 추출 데이터 전송 (우선 json 파일명, img URL 테스트로 전송해 봄)
    #data = {"jsonName": jsonName, "imgURL": imgURL}
    #res = requests.post('http://52.79.47.165:4000/lambda', data=data)
    #print('res >>', res)
    

#response.status_code
#response.text
```