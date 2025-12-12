# GitHub'a Yükleme Talimatları

## 1. GitHub'da Repository Oluşturun
- https://github.com/new adresine gidin
- Repository name: `arazim-privacy`
- Public seçin
- "Create repository" tıklayın

## 2. Terminal'de Şu Komutları Çalıştırın

```bash
cd /Users/onur/Documents/arazim-privacy
git remote add origin https://github.com/onursir/arazim-privacy.git
git branch -M main
git push -u origin main
```

## 3. GitHub Pages'i Aktif Edin
1. GitHub repository sayfasına gidin
2. Settings → Pages
3. Source: "Deploy from a branch" seçin
4. Branch: `main` / `/ (root)` seçin
5. Save tıklayın

## 4. Privacy Policy URL'si
Birkaç dakika sonra şu URL'de yayında olacak:
https://onursir.github.io/arazim-privacy/

Bu URL'yi App Store Connect'te Privacy Policy URL olarak kullanın.

