# 외부망 차단 환경 Git Patch 반입/반출 실용 절차

## 목적
코드 변경사항을 Patch 파일로 반출하고 반입하는 최소한의 실용적 절차

---

## 1. 반출 절차 (보내는 측)

### 1.1 Patch 생성
```bash
# 특정 시점부터 현재까지 모든 변경사항을 하나의 patch로
git format-patch <시작커밋>..HEAD --stdout > all_changes.patch

# 예: 3ab59cc부터 HEAD까지
git format-patch 3ab59cc..HEAD --stdout > all_changes.patch
```

### 1.2 확인
```bash
# patch 파일이 제대로 생성되었는지 확인
ls -lh all_changes.patch

# patch 내용 미리보기
head -20 all_changes.patch
```

---

## 2. 반입 절차 (받는 측)

### 2.1 상태 확인
```bash
# 1. working tree clean 확인
git status

# 2. 현재 HEAD 확인 (시작 커밋과 일치해야 함)
git rev-parse HEAD
```

### 2.2 백업
```bash
# 롤백용 백업 브랜치 생성
git branch backup_$(date +%Y%m%d_%H%M%S)
```

### 2.3 Patch 적용
```bash
# 3-way merge로 patch 적용
git am --3way all_changes.patch
```

### 2.4 결과 확인
```bash
# 최종 커밋 확인
git log --oneline -1
```

### 2.5 실패시 롤백
```bash
# patch 적용 중단
git am --abort

# 백업 브랜치로 복구
git reset --hard backup_*
```

---

## 3. 자주 쓰는 패턴

### 여러 커밋을 하나로 합쳐서 보낼 때
```bash
# 반출 측
git reset --soft <시작커밋>
git commit -m "통합 변경사항"
git format-patch <시작커밋>..HEAD --stdout > merged.patch
```

### 특정 파일만 patch로 만들 때
```bash
# 반출 측
git diff <시작커밋>..HEAD -- specific_file.cpp > file_only.patch

# 반입 측
git apply file_only.patch
git add .
git commit -m "적용: specific_file.cpp 변경"
```

---

## 4. 한 장 요약

| 단계 | 명령어 |
|------|--------|
| **반출** | `git format-patch <시작커밋>..HEAD --stdout > patch.patch` |
| **상태확인** | `git status` |
| **백업** | `git branch backup_$(date +%Y%m%d)` |
| **반입** | `git am --3way patch.patch` |
| **롤백** | `git am --abort` → `git reset --hard backup_*` |

---
