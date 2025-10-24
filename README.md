# Hello Vercel

Vercel에 배포 가능한 간단한 웹페이지입니다.

## 프로젝트 소개

이 프로젝트는 Vercel 배포를 테스트하기 위한 기본적인 HTML 웹페이지입니다. 별도의 빌드 과정 없이 바로 배포할 수 있습니다.

## Vercel에 배포하는 방법

### 방법 1: Vercel CLI 사용 (추천)

1. **Vercel CLI 설치**
   ```bash
   npm install -g vercel
   ```

2. **로그인**
   ```bash
   vercel login
   ```

3. **배포**
   프로젝트 디렉토리에서 다음 명령어를 실행합니다:
   ```bash
   vercel
   ```

   처음 배포 시 몇 가지 질문이 나타납니다:
   - Set up and deploy? → `Y`
   - Which scope? → 원하는 계정 선택
   - Link to existing project? → `N`
   - What's your project's name? → 원하는 이름 입력 (예: hello-vercel)
   - In which directory is your code located? → `./`

4. **프로덕션 배포**
   ```bash
   vercel --prod
   ```

### 방법 2: GitHub 연동 (자동 배포)

1. **GitHub에 코드 푸시**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Vercel 웹사이트 접속**
   - [vercel.com](https://vercel.com)에 접속
   - GitHub 계정으로 로그인

3. **새 프로젝트 생성**
   - "Add New..." → "Project" 클릭
   - GitHub 리포지토리 선택
   - "Import" 클릭

4. **프로젝트 설정**
   - Framework Preset: `Other` (정적 HTML 파일이므로)
   - Root Directory: `./`
   - Build Command: 비워두기 (정적 파일)
   - Output Directory: 비워두기
   - "Deploy" 클릭

5. **자동 배포 설정 완료**
   - 이후 `main` 브랜치에 푸시할 때마다 자동으로 배포됩니다
   - Pull Request를 만들면 미리보기 배포가 자동으로 생성됩니다

### 방법 3: Vercel 웹 인터페이스에서 직접 배포

1. **Vercel 대시보드 접속**
   - [vercel.com](https://vercel.com) 로그인

2. **수동 배포**
   - "Add New..." → "Project" 클릭
   - "Import Git Repository" 대신 파일을 직접 업로드할 수도 있습니다
   - 프로젝트 파일들을 드래그 앤 드롭

## 배포 후 확인사항

배포가 완료되면 Vercel이 제공하는 URL을 받게 됩니다:
- 미리보기 URL: `https://your-project-name.vercel.app`
- 프로덕션 URL: 커스텀 도메인 설정 가능

## 커스텀 도메인 설정

1. Vercel 프로젝트 대시보드에서 "Settings" → "Domains" 이동
2. 원하는 도메인 입력
3. DNS 설정 업데이트 (Vercel이 제공하는 안내 따라하기)

## 환경 변수 설정 (필요시)

1. Vercel 대시보드에서 프로젝트 선택
2. "Settings" → "Environment Variables" 이동
3. 필요한 환경 변수 추가

## 로컬에서 테스트

간단한 로컬 서버로 테스트하려면:

```bash
# Python 3가 설치되어 있다면
python3 -m http.server 8000

# Node.js가 설치되어 있다면
npx serve
```

브라우저에서 `http://localhost:8000`으로 접속하여 확인할 수 있습니다.

## 프로젝트 구조

```
hello-vercel/
├── index.html      # 메인 페이지
└── README.md       # 이 파일
```

## 추가 리소스

- [Vercel 공식 문서](https://vercel.com/docs)
- [Vercel CLI 문서](https://vercel.com/docs/cli)
- [Vercel 배포 가이드](https://vercel.com/docs/deployments/overview)

## 라이선스

MIT
