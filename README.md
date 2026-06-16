# Engineering Notes

Technical notes from real project work: implementation decisions, debugging paths, API/auth flow issues, and clean-code trade-offs.

프로젝트를 구현하면서 생긴 기술적 판단과 문제 해결 과정을 기록합니다.
단순한 공부 기록이 아니라, 왜 이 구조가 필요했는지, 문제가 어디서 시작됐는지,
어떤 흐름으로 추적했고 다음에는 어떤 결정을 반복할지를 남깁니다.

## Why Before How

- Start from the problem, not the concept name.
- Trace the data flow before changing code.
- Keep the decision and trade-off visible.
- Turn project questions into reusable engineering notes.

## Structure

```text
engineering-notes/
├── 00-index/
│   └── README.md
├── 10-projects/
│   └── README.md
├── 20-backend/
│   └── README.md
├── 30-troubleshooting/
│   └── README.md
├── 40-decisions/
│   └── README.md
└── 90-templates/
    ├── question-note.md
    └── troubleshooting-note.md
```

## Note Types

| Type | Purpose |
|---|---|
| Project notes | Questions and decisions from a specific project |
| Backend notes | Java, Spring Boot, JPA, Security, API, database |
| Troubleshooting | What broke, how it was traced, and how it was fixed |
| Decision records | Trade-offs and reasons behind implementation choices |

## Current Notes

- [TFTgogo authentication flow](10-projects/tftgogo/auth/auth-flow.md)
- [Browser and request basics](20-backend/http/browser-and-request-basics.md)
- [JWT session vs token basics](20-backend/security/jwt-session-vs-token.md)
- [PowerShell command reference](30-troubleshooting/tooling/powershell-command-reference.md)

## Migration Rule

When moving a blog post into this repository:

1. Keep the original question.
2. Remove blog-only styling and personal filler.
3. Add the project context.
4. Write the decision, trade-off, and final lesson.
5. Link back to the original blog post when useful.

## Links

- Blog: [make4me.tistory.com](https://make4me.tistory.com/)
- GitHub Profile: [BeanCan0325](https://github.com/BeanCan0325)
