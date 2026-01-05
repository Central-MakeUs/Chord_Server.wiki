# 1. 브랜치 네이밍 규칙
모든 작업 브랜치는 이슈 기반으로 생성한다. 
<br>
```csharp
feature/#이슈번호
bug/#이슈번호
refactor/#이슈번호
enhancement/#이슈번호
deployment/#이슈번호
```
* 브랜치 타입은 Issue 라벨과 일치해야 한다.
* 하나의 브랜치는 하나의 이슈만 담당한다.
<br><br><br>

# 2. 브랜치 구조
```css
(작업 브랜치) → dev → main
```
### 작업 브랜치
* 실제 기능 개발이 이루어지는 브랜치
* dev 브랜치로 Pull Request를 통해 병합
* 병합 후 브랜치 삭제
### dev 브랜치
* 기능 통합 및 테스트용 브랜치
* 여러 작업 브랜치의 변경사항을 병합
* 검증 완료 후 main 브랜치로 병합
### main 브랜치
* 운영 및 배포 브랜치
* dev 브랜치에서만 병합 가능 

<br><br><br>
# 3. 브랜치 생성 예시
```bash
git checkout dev
git pull
git checkout -b feature/#12
```

<br><br><br>

# 4. 브랜치 삭제 예시
```bash
git checkout dev
git pull origin dev
git branch -d feature/#14
git push origin --delete feature/#14
```