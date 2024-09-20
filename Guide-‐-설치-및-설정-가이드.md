# 프로젝트 설치 및 설정 가이드 <br/><br/>

## 요구 사항 (Prerequisites)
이 프로젝트를 실행하기 전에 다음이 필요합니다.
- Node.js(v18 이상)
- Yarn(4.1.1 권장)
- Git <br/>
## 1. 프로젝트 클론 (Clone the repository)
먼저 로컬 환경에 프로젝트를 클론합니다.

```bash
git clone https://github.com/Attica-org/athens-client.git
cd athens-client
```
<br/>
## 2. 의존성 설치 (Install dependencies)
Yarn을 사용하여 의존성을 설치합니다.
```bash
yarn install
```
<br/>
## 3. 환경 변수 설정 (Set up environment variables)
루트 경로에 .env 파일을 생성하고, 필요한 환경 변수를 설정합니다. <br/>
.env 파일이 필요하신 분은 아래의 메일 중 하나로 연락을 주시기 바랍니다.
- dh723@jbnu.ac.kr
- wndqhr__@naver.com 
<br/>
## 4. 애플리케이션 실행 (Run the application)
개발 환경에서 프로젝트를 실행하려면 다음 명령어를 사용하세요.
```bash
yarn dev
```