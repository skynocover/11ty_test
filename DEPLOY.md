# 部署到 GitHub Pages 說明

## 前置準備

1. 確保你的 GitHub 儲存庫名稱與 `package.json` 中的 `build-gh` script 路徑一致
   - 如果你的儲存庫名稱是 `my-blog`，則更新 `build-gh` 為：
   ```json
   "build-gh": "PATH_PREFIX=/my-blog/ eleventy"
   ```

2. 初始化 Git 並推送到 GitHub：
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

## 設定 GitHub Pages

1. 前往你的 GitHub 儲存庫
2. 點擊 **Settings** > **Pages**
3. 在 **Source** 下選擇 **GitHub Actions**

## 自動部署

當你推送程式碼到 `main` 分支時，GitHub Actions 會自動：
1. 安裝依賴
2. 建置網站
3. 部署到 GitHub Pages

你的網站將會在以下網址可用：
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

## 本地測試 GitHub Pages 路徑

如果要在本地測試 GitHub Pages 的路徑配置：
```bash
PATH_PREFIX=/YOUR_REPO_NAME/ pnpm start
```

## 手動觸發部署

如果需要手動觸發部署：
1. 前往 **Actions** 標籤
2. 選擇 **Deploy to GitHub Pages** workflow
3. 點擊 **Run workflow**

## 疑難排解

### 如果部署失敗
1. 檢查 Actions 標籤中的錯誤訊息
2. 確認 `pnpm-lock.yaml` 已經提交
3. 確認所有檔案路徑使用 `{{ path | url }}` filter

### 如果樣式或連結錯誤
1. 檢查 `PATH_PREFIX` 是否正確設定
2. 確認所有資源連結都使用 `{{ '/path' | url }}` 格式
3. 清除瀏覽器快取後重新載入