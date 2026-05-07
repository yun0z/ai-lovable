# 스마트 가계부 대시보드 (Vue 3 + json-server)

Vue 3 (Composition API) + Pinia + Bootstrap 5 + Google Charts + Font Awesome + Axios + json-server

## 실행 방법

```bash
npm install
npm start          # json-server(3001) + vite(5173) 동시 실행
```

또는 따로 실행:

```bash
npm run server     # http://localhost:3001  (json-server)
npm run dev        # http://localhost:5173  (vite)
```

## 구조
- `db.json` — 샘플 거래 100건
- `src/api/axios.js` — axios 인스턴스 (baseURL: localhost:3001)
- `src/stores/transactions.js` — Pinia 스토어 (axios로 json-server 연결)
- `src/views/Dashboard.vue` — 통계 카드 + Google Charts
- `src/views/Transactions.vue` — 거래내역 검색/필터/삭제

## 사용 기술
- Vue 3 (Composition API, `<script setup>`)
- Pinia (스토어)
- Vue Router 4
- Bootstrap 5
- Google Charts (vue-google-charts)
- Font Awesome 6
- Axios
- json-server
- Vite (ESM/ES2015+ 빌드)
