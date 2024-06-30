## 🎋 Branch Convention
> github flow를 부분 수정해서 사용해요.

- `main` : prod release
- `develop` : dev release
- `feat/{JIRA_TICKET_NUM}` : feature develop 

<br>

## 🌱 Commit Convention

- [angular commit convention](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)을 사용해요.
- scope는 옵션, type과 summary는 필수!

```
<type>(<scope>): <short summary>
  │       │             │
  │       │             └─⫸ Summary in present tense. Not capitalized. No period at the end.
  │       │
  │       └─⫸ Commit Scope: animations|bazel|benchpress|common|compiler|compiler-cli|core|
  │                          elements|forms|http|language-service|localize|platform-browser|
  │                          platform-browser-dynamic|platform-server|router|service-worker|
  │                          upgrade|zone.js|packaging|changelog|docs-infra|migrations|
  │                          devtools
  │
  └─⫸ Commit Type: build|ci|docs|feat|fix|perf|refactor|test
```

<br>

## 💻 Java Convention

- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 사용해요.
- [여기 페이지](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)를 이용해 IntelliJ에 세팅하여 사용해주세요! 
