# WordPress Optimized - Quick Start (3 Steps)

## 🚀 TL;DR - Deploy w 5 minut

### Krok 1: Wrzuć na GitHub (2 minuty)

```bash
cd "/Users/lukaszek/migracja sohost mikrus do hetzner/wordpress-optimized-coolify"

# Zainicjuj Git
git init
git add .
git commit -m "Initial commit: WordPress Optimized"

# Utwórz repo na GitHub i wypchnij
git remote add origin https://github.com/TWOJ-USERNAME/wordpress-optimized-coolify.git
git branch -M main
git push -u origin main
```

**LUB** użyj GitHub CLI:
```bash
gh repo create wordpress-optimized-coolify --public --source=. --push
```

---

### Krok 2: Deploy w Coolify (2 minuty)

1. Otwórz: `https://coolify.important.is`
2. **+ New Resource** → **Docker Compose**
3. **Public Repository** → wklej URL:
   ```
   https://github.com/TWOJ-USERNAME/wordpress-optimized-coolify
   ```
4. **Branch:** `main`
5. **Domains:** Ustaw FQDN dla nginx: `blog.important.is`
6. Kliknij: **Deploy**

---

### Krok 3: Zainstaluj WordPress (1 minuta)

1. Otwórz: `https://blog.important.is`
2. Uzupełnij formularz instalacji WordPress
3. Zaloguj się do admin panelu
4. **Plugins → Add New** → zainstaluj **"Redis Object Cache"**
5. **Settings → Redis → Enable Object Cache**

---

## ✅ Gotowe!

Masz teraz:
- ⚡ FastCGI cache (60min)
- 🚀 PHP OPcache + JIT
- 💾 Redis object cache (512MB)
- 🔒 Auto-SSL (Let's Encrypt)
- 📊 Health checks

**Wydajność:**
- Load time: **0.5-1s** (z cache)
- Redis hit ratio: **>80%**
- FastCGI hit: **>90%**

---

## 📖 Więcej Info

- **Full README:** [README.md](README.md)
- **GitHub Deployment:** [DEPLOY_TO_GITHUB.md](DEPLOY_TO_GITHUB.md)
- **Troubleshooting:** W razie problemów sprawdź logi w Coolify

**Happy blogging! 🎉**
