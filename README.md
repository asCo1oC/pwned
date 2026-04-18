# CVE-2025-8110: Gogs Symlink RCE

> ⚠️ **WARNING**: This tool is for educational and authorized security testing purposes only. 
> Use responsibly and only on systems you have explicit permission to test.

![Python](https://img.shields.io/badge/python-3.7+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-POC-yellow.svg)

## 📋 Описание

Эксплойт для уязвимости **CVE-2025-8110** в Gogs Git Service, позволяющей выполнить произвольный код через перезапись файла `.git/config` с использованием символьных ссылок (symlink).

### 🔍 Техническая суть уязвимости

Уязвимость возникает из-за недостаточной валидации путей при обновлении содержимого файлов через API Gogs:

1. Атакующий создаёт репозиторий с файлом-сирлинком: `symlink → .git/config`
2. Через API `PUT /contents/symlink` отправляет вредоносное содержимое
3. Gogs, не проверяя тип файла, вызывает `os.OpenFile("symlink", O_WRONLY)`
4. Ядро Linux прозрачно перенаправляет запись на целевой файл сирлинка → `.git/config`
5. В `.git/config` прописывается параметр `core.sshCommand = <payload>`
6. При любой Git-операции (clone, fetch, webhook) выполняется произвольная команда

### 🎯 Условие успешной эксплуатации

| Требование | Статус |
|------------|--------|
| Доступ к веб-интерфейсу Gogs | ✅ |
| Учётная запись с правами создания репозиториев | ✅ |
| Валидный API-токен пользователя | ✅ |
| **Gogs запущен от root** | 🔥 Критично для получения root-шелла |

## 🛠 Требования

### Системные
- Python 3.7+
- Linux / macOS / WSL

### Зависимости
```bash
pip install requests
