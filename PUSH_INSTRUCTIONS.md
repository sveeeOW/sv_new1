# Как выложить репозиторий на GitHub

Репозиторий **sv_new1** готов локально. Чтобы связать его с вашим GitHub:

## 1. Создайте репозиторий на GitHub

1. Откройте https://github.com/new  
2. **Repository name:** `sv_new1`  
3. Описание (по желанию): `Анализ рынка СКУД в РФ за 2025 год`  
4. Выберите **Public**, не добавляйте README, .gitignore и лицензию (всё уже есть локально).  
5. Нажмите **Create repository**.

## 2. Привяжите локальный репозиторий и выполните push

В терминале (в папке `sv_new1` или из корня cursor):

```powershell
cd "c:\Users\ekorn\OneDrive\Documents\cursor\sv_new1"
git remote add origin https://github.com/sveeeOW/sv_new1.git
git add .
git commit -m "Initial commit: анализ рынка СКУД РФ 2025, игроки и доли"
git branch -M main
git push -u origin main
```

При первом `git push` может потребоваться вход в GitHub (браузер или токен).

После выполнения этих шагов репозиторий будет доступен по адресу: **https://github.com/sveeeOW/sv_new1**
