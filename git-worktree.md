## git worktree

### 🧩 기본 개념

보통 Git 저장소는 하나의 “작업 디렉터리”만 있어요:
```
my-repo/
├── .git/
├── src/
├── README.md
```

```bash
# 기존 저장소에서 main 브랜치가 있다고 할 때
cd my-repo

# feature 브랜치를 위한 새 작업 디렉터리를 만듭니다
git worktree add ../my-repo-feature feature

# 아래와 같은 구조가됨
# 둘다 같은 .git 히스토리를 공유하지만, 각 폴도는 서로 독립된 워킹 디렉토리임
my-repo/           ← main 브랜치
my-repo-feature/   ← feature 브랜치 (별도 디렉터리)
```

| 기능 | 설명
-- | --
브랜치 병렬 작업 | 여러 브랜치를 동시에 열어두고 수정 가능
빌드/테스트 분리 | 하나는 빌드용, 하나는 실험용으로 사용
속도 빠름       | 새 복제(clone)보다 훨씬 가볍고 빠름
충돌 방지       | 동일 저장소에서 서로 다른 버전을 안전하게 수정 가능

Cursor 2.0 에서 에이전트 마다 각기 다른 worktree 를 사용하여 동시에 코드 생성/수정



## git clone 으로 하는것과는 무슨 장점이 있지??

### 🧩 1. 핵심 차이 요약

| 항목 | git clone | git worktree |
| -- | -- | -- |
저장소 구조 | .git 폴더가 각 복제본에 존재 → 각각 별도 저장소 | 하나의 .git 폴더를 공유 → 여러 작업 디렉터리만 추가
디스크 사용량 | 코드 전체와 히스토리를 모두 복제 → 용량 큼 | Git 데이터(히스토리)는 공유 → 매우 가벼움
생성 속도 | 원격 fetch → clone → checkout (느림) | 이미 로컬에 있는 데이터를 사용 → 즉시 생성
브랜치 전환 | 각 clone은 독립적으로 전환 가능하지만 중복됨 | 각 worktree는 서로 다른 브랜치로 동시에 존재
일관성 | 서로 다른 복제본이라 설정/후크 등이 다를 수 있음 | 동일 저장소의 설정, 후크, remotes 완전히 공유
삭제/관리 | 수동으로 정리해야 함 | git worktree remove로 안전하게 제거 가능


### ⚙️ 2. 실제 예시 비교

❌ git clone 방식
```bash
git clone https://github.com/user/project.git project-main
git clone https://github.com/user/project.git project-feature
```
- 두 폴더 모두 .git 폴더 포함
- 전체 Git 히스토리를 2번 저장 → 용량 2배
- 원격에서 fetch 필요 → 느림
- 설정이 각각 다를 수 있음 (.git/config가 각자 다름)


✅ git worktree 방식
```bash
cd project-main
git worktree add ../project-feature feature
```
- .git 폴더는 하나만 존재
- feature 폴더에는 .git 대신 .git **파일(포인터)**만 들어 있음
- 모든 커밋, 브랜치, 원격 정보는 동일하게 공유
- 새로운 브랜치를 바로 쓸 수 있음 (fetch 불필요)

📘 결론
git clone
→ 완전히 독립된 복제본이 필요할 때 (예: 실험용 repo, 외부 협력자용)

git worktree
→ 같은 저장소에서 여러 브랜치를 동시에 다뤄야 할 때
(예: hotfix와 feature를 병렬 작업, 여러 AI 에이전트가 같은 repo 수정)

---

<html>
<body>
<!--StartFragment--><html><head></head><body><p>좋아요 👍<br>
그럼 이번엔 “이걸 왜 써야 하는지”를 진짜 체감할 수 있도록<br>
<strong>개발자가 실제로 <code inline="">git worktree</code>를 쓰는 구체적인 시나리오</strong>로 보여드릴게요.</p>
<hr>
<h2>🧩 시나리오 1 — “리뷰 중인 브랜치와 내 브랜치를 동시에 보고 싶을 때”</h2>
<h3>상황</h3>
<ul>
<li>
<p><code inline="">main</code> 브랜치는 깨끗하게 유지해야 함</p>
</li>
<li>
<p>동시에 다른 사람이 올린 <code inline="">feature/login</code> 브랜치를 살펴보고 수정 테스트도 하고 싶음</p>
</li>
</ul>
<h3>기존 방식 (<code inline="">git clone</code>)</h3>
<pre><code class="language-bash">git clone https://github.com/team/app.git app-main
git clone https://github.com/team/app.git app-review
</code></pre>
<p>→  두 레포는 <strong>서로 완전히 다른 복제본</strong><br>
→  용량 2배, 원격 fetch 2번, LFS가 있다면 시간도 2배</p>
<h3><code inline="">git worktree</code> 방식</h3>
<pre><code class="language-bash">cd app-main
git fetch origin feature/login
git worktree add ../app-review feature/login
</code></pre>
<p><strong>결과</strong></p>
<pre><code>app-main/   → main 브랜치
app-review/ → feature/login 브랜치
</code></pre>
<p>→  두 폴더가 같은 Git 히스토리를 공유하므로 용량 거의 증가 없음<br>
→  <code inline="">app-main</code>에서는 개발 계속, <code inline="">app-review</code>에서는 리뷰 테스트 가능<br>
→  두 폴더를 IDE에서 동시에 열 수 있음</p>
<p>💡 <strong>효과:</strong><br>
“내 코드(main)”와 “리뷰할 코드(feature/login)”를 동시에 띄워놓고 비교하거나 빌드 테스트 가능.<br>
브랜치 전환으로 인한 파일 충돌/덮어쓰기 걱정이 없음.</p>
<hr>
<h2>🧠 시나리오 2 — “버그 긴급 수정 중인데, 다른 기능도 동시에 작업해야 할 때”</h2>
<h3>상황</h3>
<ul>
<li>
<p><code inline="">feature/payment</code> 브랜치 작업 중</p>
</li>
<li>
<p>갑자기 <code inline="">main</code> 브랜치에서 <strong>긴급 버그 수정(hotfix)</strong> 요청이 들어옴</p>
</li>
<li>
<p>브랜치를 바꾸면 작업 파일이 덮어써질 수 있어서 위험함</p>
</li>
</ul>
<h3>기존 방식</h3>
<ul>
<li>
<p>브랜치 전환 전 <code inline="">git stash</code>로 임시 저장</p>
</li>
<li>
<p><code inline="">git checkout main</code> → 버그 수정</p>
</li>
<li>
<p>다시 <code inline="">git stash pop</code> → 충돌 가능성 😩</p>
</li>
</ul>
<h3><code inline="">git worktree</code> 방식</h3>
<pre><code class="language-bash"># 현재 feature/payment 브랜치에서 작업 중
git worktree add ../app-hotfix main
cd ../app-hotfix
# 버그 수정 후 커밋 &amp; 푸시
git commit -am "fix: payment bug"
git push origin main
</code></pre>
<p>이제 <code inline="">app-hotfix</code>에서 핫픽스 완료 후,<br>
<code inline="">app-main</code>이나 <code inline="">app-feature</code>로 돌아가 계속 개발할 수 있음.</p>
<p>💡 <strong>효과:</strong><br>
브랜치 전환 없이 두 브랜치의 작업을 완벽히 분리.<br>
stashing, reset 불필요.<br>
“급한 수정 + ongoing 작업”을 동시에 처리 가능.</p>
<hr>
<h2>🧪 시나리오 3 — “대형 레포에서 여러 버전을 동시에 빌드/테스트”</h2>
<h3>상황</h3>
<ul>
<li>
<p>게임엔진, OS 커널, 대형 서비스 등</p>
</li>
<li>
<p>서로 다른 브랜치(또는 릴리즈 버전)를 동시에 빌드/벤치마크해야 함</p>
</li>
</ul>
<h3>기존 방식</h3>
<ul>
<li>
<p>각 브랜치를 clone → 수십 GB 중복 데이터</p>
</li>
</ul>
<h3><code inline="">git worktree</code> 방식</h3>
<pre><code class="language-bash">git worktree add ../v1.2 release/1.2
git worktree add ../v2.0 release/2.0
</code></pre>
<p>→ <code inline="">.git</code> 데이터는 하나, 각 디렉터리에는 소스만 복사됨<br>
→ 빌드 서버나 CI 파이프라인에서<br>
서로 다른 버전을 <strong>병렬 빌드</strong> 가능 (디스크 효율적)</p>
<p>💡 <strong>효과:</strong><br>
수십 GB 절약 + 빠른 브랜치 준비 + 빌드 파이프라인 단순화</p>
<hr>
<h2>🤖 Cursor 2.0 과의 연관성</h2>
<p>Cursor AI 2.0에서 <strong>여러 AI 에이전트가 병렬로 코드 생성/수정</strong>을 수행할 때<br>
각 에이전트가 같은 레포를 건드리면 충돌이 납니다.</p>
<p>그래서 Cursor는 다음처럼 처리합니다 👇</p>
<blockquote>
<p>각 에이전트마다 <code inline="">git worktree</code>로 별도의 작업 디렉터리를 생성 →<br>
서로 다른 브랜치/복제본 위에서 동시에 코드 수정 및 테스트 →<br>
결과를 diff로 비교 후 merge</p>
</blockquote>
<p>이 덕분에 “AI끼리 충돌 없이 협업하는” 게 가능해진 거예요.</p>
<hr>
<h2>✅ 정리</h2>

상황 | git clone | git worktree
-- | -- | --
코드 리뷰, 병렬 브랜치 작업 | 느림, 용량 큼 | 빠르고 효율적
긴급 수정 중 병행 작업 | stash 필요, 충돌 위험 | 완전 분리, 안전
대형 프로젝트 빌드 | 용량 낭비, 느림 | 경량, 빠른 세팅
여러 AI/CI가 동시에 작업 | 충돌 가능 | 독립된 작업환경 제공


<hr>
<p>원하신다면 위 시나리오 중 하나(예: “hotfix 중 feature 개발”)를<br>
<strong>실제 명령어 + 폴더 구조 변화 + commit log 예시</strong>로 단계별로 재현해드릴 수도 있어요.<br>
그걸로 보면 “아, 이래서 worktree를 쓰는구나” 하고 완전히 이해될 거예요.<br>
그렇게 보여드릴까요?</p></body></html><!--EndFragment-->
</body>
</html>
