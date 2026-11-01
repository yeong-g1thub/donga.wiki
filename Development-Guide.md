# Development Guide

## 1. 브랜치 규칙
- main: 안정적인 코드가 유지되는 브랜치
- feature/기능명: 새로운 기능 개발, 해당 기능 관련 수정
- fix/문제명: 버그 수정

예시: feature/login, fix/signup-error

## 2. Issue 작성 규칙
- 작업 목적과 필요한 기능을 구체적으로 작성합니다.
- 완료 조건과 테스트 방법을 작성합니다.
- 하나의 Issue에는 가능한 한 명확한 작업 하나를 배정합니다.

## 3. 커밋 메시지 규칙
- feat: 새로운 기능
- fix: 오류 수정
- docs: 문서 수정
- test: 테스트 추가 또는 수정
- refactor: 코드 구조 개선
- chore: 기타 (타 태그로 분류하기엔 애매하거나 사소한 사항들)

예시: feat: add login page

## 4. Pull Request 규칙
1. 작업 브랜치에서 변경 사항을 작성합니다.
2. Pull Request를 생성합니다.
3. 변경 내용과 테스트 결과를 설명합니다.
4. 팀원의 코드 리뷰를 받습니다.
5. 승인 및 필요한 검사를 완료한 후 병합합니다.

## 5. 병합 전 확인 사항
- 관련 테스트가 통과했는가?
- 기존 기능에 문제가 없는가?
- 필요한 문서를 수정했는가?
- 민감한 정보나 비밀번호가 포함되지 않았는가?

## 6. 관련 문서
- [Getting Started](https://github.com/yeong-g1thub/donga/wiki/Getting-Started)
- [Troubleshooting](https://github.com/yeong-g1thub/donga/wiki/Troubleshooting)

_추후 수정이 이루어질 수 있습니다. (2026.11.01)_