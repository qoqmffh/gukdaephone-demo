# 사물 GLB 넣는 곳

`<이름>.glb` 를 이 폴더에 넣고 새로고침하면, 그 사물은 코드로 만든 임시 모양 대신 GLB로 그려진다(코드 수정 없음).

- 이름: `src/props/specs.ts` 의 PROP_NAMES (예: `sign_stand.glb`, `tree.glb`)
- 기준점: 바닥 가운데, 앞면 +Z, 단위 m (크기는 specs.ts 의 size 와 맞추기)
- 충돌체는 GLB 모양과 상관없이 specs.ts 값으로 붙는다
- 공유용 빌드(build:share)는 이 폴더의 GLB도 JS 안에 같이 넣는다
