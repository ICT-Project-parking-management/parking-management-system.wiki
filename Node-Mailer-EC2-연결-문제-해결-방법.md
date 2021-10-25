## Node Mailer - EC2 호환 문제
- Node mailer 라이브러리 및 Gmail SMTP를 활용하여 로컬에서 이메일을 전송할 때는 문제없이 잘 작동
- EC2에 올라가면 정상적으로 작동하지 않는 경우 발생

### 해결 방법 1. AWS SES(Simple Email Service)를 사용
- 물론 직접 구현이 아니라 추가 비용을 고려해야지만
- Lambda와 같은 다른 상품에 결합해서 사용할 수 있는 추가적인 장점
- 간단하게 구현 가능

### 해결 방법 2. Node Mailer 설정 변경
- 먼저 로그인이 유효하지 않다는 에러가 발생하는 경우가 있다. 
   - 그 경우 아래 링크를 참고하여 문제를 해결한다.
   - https://mondaysickness.com/2019/08/18/nodemailer-gmail-invalid-login-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0/
- 추가로 로컬에서 전송할 때 필요한 프로퍼티와 EC2에서 전송할 때 추가적으로 필요한 프로퍼티들이 존재
    - 아래 스니펫을 참고해서 `servcie` 등과 같이 추가적으로 필요한 프로퍼티들을 추가해준다.
```
async sendGamil = () => {
    var transporter = nodemailer.createTransport({
        host: 'stmp.gmail.com',
        service: 'gmail',
        serverConnection: false,
        port: 587,
        tls: {
             cipers: 'SSLv3'
        },
        requireTLS: true,
        auth: {
              ...
        }
    });

    ...
}
```
- 마지막으로 EC2의 바운더리 정책을 수정한다.
    - 465(SMTP) 포트와 587(사용하는 포트)포트를 열어준다.
