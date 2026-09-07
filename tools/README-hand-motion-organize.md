# Hand Motion → design-portfolio 정리 키트

Cloud Agent는 `design-portfolio`에 푸시 권한이 없어, Mac에서 적용하는 키트를 제공합니다.

## 적용 방법

```bash
cd ~/Desktop/Project
# 이 저장소(design-)에서 키트를 받은 뒤:
tar -xzf design-/tools/hand-motion-organize-kit.tgz
cd hand-motion-organize-kit
./APPLY.sh ~/Desktop/Project/design-portfolio
cd ~/Desktop/Project/design-portfolio
git commit -m "Organize Hand Motion into portfolio works structure"
git push origin main
```

## 결과 구조

- `public/works/hand-motion/` — 웹 데모 (포트폴리오에서 `/works/hand-motion/`)
- `projects/hand-motion/` — Python 소스
- Work 항목: `/work/hand-motion` + 데모 버튼
- `hand-motion-web/`(HT Eng 등) 제거
