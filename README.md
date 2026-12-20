name: Build War Villages Online

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  server-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Установка зависимостей сервера
        working-directory: server
        run: |
          if [ -f package-lock.json ]; then npm ci; else npm install; fi

      - name: Тесты сервера
        working-directory: server
        run: npm test

      - name: Проверка типов TypeScript (не блокирует сборку)
        working-directory: server
        continue-on-error: true
        run: npm run build

  build-apk:
    runs-on: ubuntu-latest
    needs: server-tests
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Установка cryptography
        run: pip install cryptography

      - name: Проверка исходного APK
        run: |
          if [ ! -f WarVillages_v169.apk ]; then
            echo "Положите WarVillages_v169.apk в корень репозитория" >&2
            exit 1
          fi

      - name: Ключ подписи из секретов
        env:
          WV_KEY_PEM: ${{ secrets.WV_KEY_PEM }}
          WV_CERT_PEM: ${{ secrets.WV_CERT_PEM }}
        run: |
          mkdir -p signing
          printf '%s\n' "$WV_KEY_PEM"  > signing/wv-release.key.pem
          printf '%s\n' "$WV_CERT_PEM" > signing/wv-release.cert.pem
          chmod 600 signing/wv-release.key.pem

      - name: Сборка и подпись APK
        env:
          WV_SERVER_URL: ${{ secrets.WV_SERVER_URL }}
        run: |
          python3 tools/build_apk.py \
            --apk WarVillages_v169.apk \
            --server "$WV_SERVER_URL" \
            --out WarVillages_Online_v170.apk

      - uses: actions/upload-artifact@v4
        with:
          name: WarVillages_Online_v170
          path: WarVillages_Online_v170.apk
