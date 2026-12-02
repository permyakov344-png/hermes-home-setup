# Перенос Hermes на домашний сервер

Инструкция для агента (OpenCode / Hermes / любой другой), который приедет
дома и перенесёт ассистента **Hermes Agent** с рабочего Windows-ПК на
**домашний сервер для фото**, чтобы работать с него с мака и с любого
домашнего устройства.

**Язык выполнения: русский.** Отчёт по каждому этапу — на русском.

---

## 0. Главные правила (нарушать нельзя)

1. **Ни один секрет не попадает в git.** Не коммить и не пушь:
   `.env`, `auth.json`, файлы `hermes-backup-*.zip`, пароли, токены,
   API-ключи. Если что-то из этого оказалось в индексе — убери через
   `git rm --cached` и **сделай force-push только если репозиторий
   приватный**; иначе считай ключ скомпрометированным и сообщи об этом.
2. **В самой инструкции секретов нет** — только плейсхолдеры вида
   `<СОЗДАЙ_ПАРОЛЬ>`. Так и должно оставаться.
3. **Telegram-бот работает только с одной машины одновременно.**
   Токен не может слушать два шлюза — будет `409 Conflict`.
   Поэтому бот переезжает на сервер, а на Windows шлюз выключается.
4. **Не удаляй и не переписывай ничего на Windows-ПК** без явной
   просьбы. Перенос = копия + выключение старого, не удаление.
5. **Не ломай то, что уже работает.** Все 14 репозиториев, бот
   `@pasha344ai`, русский язык ответов — остаются как есть.

---

## 1. Справка: что настроено сейчас (Windows-ПК)

Нужно, чтобы после импорта проверить, что ничего не потерялось.

| Параметр | Значение |
|---|---|
| Версия Hermes | `v0.23.5 (2026.9.24) stable` |
| Каталог данных | `C:\Users\user\AppData\Local\hermes` |
| Провайдер модели | `routerai` |
| base_url | `https://routerai.ru/api/v1` |
| Модель | `deepseek/deepseek-v4.1-flash` |
| Ключ модели | переменная `OPENROUTER_API_KEY` в `.env` (провайдер `routerai`, `key_env: OPENROUTER_API_KEY`) |
| Язык ответов | `display.language: ru` + правило «всегда по-русски» в `SOUL.md` |
| Рабочая папка | `terminal.cwd: C:\Users\user\Projects` |
| Проект Hermes | «Мои проекты», slug `project`, 15 папок |
| Память | `memories/MEMORY.md` — карта репозиториев |
| Telegram | бот **@pasha344ai**, `TELEGRAM_ALLOWED_USERS=1010543888` |
| Автозапуск | Scheduled Task `Hermes_Gateway` |
| GitHub | аккаунт `permyakov344-png`, `gh` CLI авторизован |

**Имена переменных в `.env`** (значения НЕ сюда, только переносить):
`OPENROUTER_API_KEY`, `OPENROUTER_OFFICIAL_KEY`, `TELEGRAM_BOT_TOKEN`,
`TELEGRAM_ALLOWED_USERS`, плюс отладочные флаги `*_DEBUG`,
`BROWSER_*`, `TERMINAL_*`.

### Репозитории (все 14, все на GitHub и чистые)

| Локальная папка на Windows | Репозиторий на GitHub |
|---|---|
| `Projects\uglomer` | `uglomer` |
| `Projects\f3x-courses` | `f3x-courses` |
| `Projects\jeti-lua-generator` | `jeti-ballast-generator` |
| `Projects\mobula6-helper` | `mobula6-helper` |
| `Projects\proforma3d` | `proforma3d` |
| `Projects\zarjadnik-2s` | `zarjadnik-2s` |
| `Projects\servo-tester` | `servo-tester` |
| `Documents\opencode-setup` | `opencode-setup` |
| `Documents\ServoTester-URAL` | `ServoTester-URAL` |
| `Documents\ServoUSBPWM` | `ServoUSBPWM` |
| `Documents\Arduino\sketch_CG` | `CG_Scale` |
| `Desktop\AirfoilStudio` | `AirfoilStudio` |
| `Documents\...\laser-studio` | `laser-studio` |
| `Documents\...\servotester-usbc` | `servotester-usbc` |

> `laser-studio` содержит `runtime/` (~132 МБ встроенный Python),
> исключённый через `.gitignore`. На сервер он **не нужен** — там ставится
> системный Python. Если лазерную программу будут запускать с сервера,
> поставь зависимости из `requirements.txt`.

---

## 2. Этап 0 — определить сервер

Прежде чем что-то делать, выясни, что это за машина. Ответы запиши в отчёт.

```bash
uname -a                     # ядро и архитектура
cat /etc/os-release          # дистрибутив
ip -4 addr show              # адреса в локальной сети
which docker && docker --version
which git curl tar
df -h                        # места хватает? (нужно ~2 ГБ)
free -h                      # памяти хватает? (нужно ~1 ГБ)
```

**Типовые случаи:**

| Что обнаружил | Что делать |
|---|---|
| Linux (Debian/Ubuntu/Fedora/Arch) с SSH | Идеально — иди на этап 1 |
| **Synology (DSM)** | Включай **Container Manager** (Docker) в Панели управления → иначе иди в ветку «NAS без Docker» |
| **QNAP (QTS)** | Включай Container Station → иначе ветка «NAS без Docker» |
| Только есть Docker, но нет root/SSH | Ветка «NAS без Docker» (Docker-образ) |
| Windows | Тот же сценарий, что и исходный ПК: `install.ps1` + Scheduled Task вместо systemd |
| Нет ни SSH, ни Docker, ни возможности ставить | **Остановись и сообщи**: этот сервер не подходит, нужен другой |

Если SSH есть — работай по SSH с этого ПК. Если сервер доступен только
по локальной сети без SSH, сообщи, какие данные нужны (адрес, доступ),
и остановись: **не пытайся вслепую ломать NAS**.

---

## 3. Этап 1 — бэкап на Windows-ПК

Выполняется **здесь**, на исходной машине.

```powershell
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe" backup -o "$env:USERPROFILE\Desktop\hermes-migration.zip" -k 1
```

Полный бэкап включает: конфиг, `.env`, `auth.json`, все профили,
память, `SOUL.md`, сессии, навыки, cron. **Это секретный файл** —
клади только на носитель / в защищённый канал, **не в git**.

Проверь, что архив создался и разумного размера (обычно 5–100 МБ):

```powershell
Get-Item "$env:USERPROFILE\Desktop\hermes-migration.zip" | Select-Object Name, Length
```

Дополнительно положи рядом копию справочных файлов (они не секретные,
но пусть будут под рукой):

```powershell
Copy-Item "$env:LOCALAPPDATA\hermes\SOUL.md" "$env:USERPROFILE\Desktop\SOUL.md"
Copy-Item "$env:LOCALAPPDATA\hermes\memories\MEMORY.md" "$env:USERPROFILE\Desktop\MEMORY.md"
```

### Передача на сервер — согласованный способ: Telegram «Избранное»

ПК и домашний сервер **в разных сетях**, поэтому по локальной сети
(`scp`) не выйдет. Способ согласован с владельцем:

1. На ПК с бэкапом открой Telegram → чат **«Избранное»** (Saved Messages).
2. Прикрепи файл `C:\Users\user\Desktop\hermes-migration.zip` (~3.5 МБ)
   и отправь **себе**.
3. Дома, на сервере: скачай его из «Избранного» в домашний каталог `~/`
   (Telegram Desktop на сервере, либо веб-версия Telegram → Сохранить как).
4. Проверь, что доехал целиком:

   ```bash
   ls -lh ~/hermes-migration.zip
   ```

   Размер должен быть ~3.5 МБ. Если файл меньше — докачивай заново.

Допустимая замена, если Telegram недоступен: **флешка** или
**приватное облако** (Яндекс.Диск / Google Drive, ссылка только твоя).

**Запрещено:** класть архив на GitHub (даже в приватный репозиторий),
в публичный облак-диск, в почту с открытым ссылочным доступом.
Внутри архива лежат `.env` и `auth.json` — ключ routerai
(на балансе есть деньги) и токен бота `@pasha344ai`.

---

## 4. Этап 2 — установка Hermes на сервере

### Ветка A: обычный Linux

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc
hermes --version
```

Если `hermes: command not found` — `export PATH="$HOME/.local/bin:$PATH"`
и добавь в `~/.bashrc`.

При проблемах: `hermes doctor` — он сам скажет, чего не хватает.

### Ветка B: NAS с Docker (Synology / QNAP)

1. Убедись, что Container Manager установлен и запущен.
2. Проверь официальный образ:
   ```bash
   docker pull nousresearch/hermes-agent:latest || docker search hermes
   ```
   Если образа нет или он не тот — **остановись и сообщи**, не выдумывай
   параметры запуска. Правильный выход в этом случае: включить SSH на NAS
   и поставить Hermes через `install.sh` под обычным пользователем
   (ветка A), либо поставить Hermes на отдельный мини-ПК.
3. Данные должны монтироваться в `/opt/data/` (см. таблицу Install layout
   в официальной документации).

### Ветка C: NAS без Docker и без SSH

**Остановись и сообщи**, что сервер не подходит. Не пытайся ставить
Hermes через веб-интерфейс NAS вручную — это не поддерживаемый путь.

---

## 5. Этап 3 — импорт бэкапа

На сервере, под тем пользователем, под которым работает Hermes:

```bash
hermes import ~/hermes-migration.zip
```

Команда напечатает **точку отката** — запиши её в отчёт, она нужна
для `hermes import <точка> --force`.

После импорта:

```bash
hermes --version
hermes doctor
```

### 6. Этап 4 — починка путей (обязательно!)

Бэкап сделан на Windows, пути там будут кривыми. Поправь:

```bash
# Рабочая папка шлюза
hermes config set terminal.cwd "$HOME/projects"

# Язык — проверь, что остался русским
hermes config get display.language      # должно быть: ru
hermes config get model.default         # deepseek/deepseek-v4.1-flash
hermes config get model.provider        # routerai
hermes config get model.base_url        # https://routerai.ru/api/v1
```

Проверь, что ключ доехал (только наличие, **значение не печатай**):

```bash
grep -q '^OPENROUTER_API_KEY=.' ~/.hermes/.env && echo "ключ на месте" || echo "КЛЮЧА НЕТ"
grep -q '^TELEGRAM_BOT_TOKEN=.' ~/.hermes/.env && echo "токен на месте" || echo "ТОКЕНА НЕТ"
```

Поправь память — пути в `MEMORY.md` теперь другие:

```bash
# Отредактируй ~/.hermes/memories/MEMORY.md:
#   - terminal.cwd  → $HOME/projects
#   - все пути Windows → пути сервера
#   - убери раздел про Scheduled Task Windows
```

Проверь `SOUL.md` — правило «отвечать всегда по-русски» должно остаться:

```bash
grep -c "русском" ~/.hermes/SOUL.md     # должно быть >= 1
```

### 7. Этап 5 — репозитории

```bash
mkdir -p ~/projects && cd ~/projects

for r in uglomer f3x-courses jeti-ballast-generator mobula6-helper \
         proforma3d zarjadnik-2s servo-tester opencode-setup \
         ServoTester-URAL ServoUSBPWM CG_Scale AirfoilStudio \
         laser-studio servotester-usbc; do
  git clone "https://github.com/permyakov344-png/$r.git" 2>&1 | tail -1
done
```

Затем пересоздай проект Hermes (пути на Windows после импорта неактуальны):

```bash
hermes project list                    # посмотри, что приехало
# удали старые папки проекта, если они ведут на несуществующие Windows-пути:
#   hermes project remove-folder project <путь>
# и добавь новые:
for d in ~/projects ~/projects/*; do
  hermes project add-folder project "$d" --label "$(basename "$d")" 2>/dev/null
done
hermes project use project
hermes project list
```

---

## 8. Этап 6 — Telegram переезжает на сервер

**Порядок критичен: сначала гасим Windows, потом поднимаем сервер.**
Иначе — `409 Conflict`.

### 8.1 На Windows-ПК — выключить шлюз

```powershell
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe" gateway stop
Disable-ScheduledTask -TaskName "Hermes_Gateway"
Get-ScheduledTask -TaskName "Hermes_Gateway" | Select-Object TaskName, State
# ожидаемое состояние: Disabled
```

Проверь, что процессов шлюза не осталось:

```powershell
Get-Process | Where-Object { $_.ProcessName -like "*hermes*" } | Select-Object Id, ProcessName
```

### 8.2 На сервере — запустить шлюз

```bash
hermes gateway install      # служба/автозапуск
hermes gateway start
hermes gateway status
```

```bash
# Лог: должен быть "Connected to Telegram (polling mode)" без 409
tail -f ~/.hermes/logs/gateway.log
```

Если сразу не подключилось — подожди 30–60 секунд, адаптер сам
переподключается (обычно до 5 попыток). `409 Conflict` после выключения
Windows означает, что старый шлюз ещё жив — вернись к 8.1.

Проверь, что бот отвечает **по-русски**.

---

## 9. Этап 7 — открыть доступ для мака

Нужно, чтобы мак мог достучаться до `hermes serve` в локальной сети.

### 9.1 Учётные данные веб-доступа

Создай пароль **сам**, не используй значения из этой инструкции.
Все три строки идут в `~/.hermes/.env` (файл должен быть `-rw-------`):

```bash
# Замени <СОЗДАЙ_ПАРОЛЬ> и <СОЗДАЙ_ИМЯ> на свои значения
cat >> ~/.hermes/.env <<'EOF'
HERMES_DASHBOARD_BASIC_AUTH_USERNAME=<СОЗДАЙ_ИМЯ>
HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=<СОЗДАЙ_ПАРОЛЬ>
HERMES_DASHBOARD_BASIC_AUTH_SECRET=<СОЗДАЙ_СЛУЧАЙНУЮ_СТРОКУ_64_СИМВОЛА>
EOF
chmod 600 ~/.hermes/.env
```

`SECRET` нужен, чтобы сессия входа переживала перезапуск; без него
придётся входить заново после каждого ребута.

### 9.2 Запуск сервера

```bash
# Узнай адрес сервера в локальной сети
ip -4 addr show | grep -oP 'inet \K[\d.]+' | grep -v '^127\.'

# Запусти, подставив свой адрес (пример: 192.168.1.50)
hermes serve --host 192.168.1.50 --port 9119
```

`--host 0.0.0.0` тоже работает, но адрес конкретной сетевой карты
безопаснее. **Не используй `--insecure`** — он всё равно не отключает
аутентификацию.

### 9.3 Автозапуск `hermes serve`

Чтобы работало после перезагрузки, создай systemd-юнит
(`~/.config/systemd/user/hermes-serve.service`):

```ini
[Unit]
Description=Hermes backend server (remote desktop access)
After=network-online.target

[Service]
ExecStart=%h/.local/bin/hermes serve --host 192.168.1.50 --port 9119
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now hermes-serve
systemctl --user status hermes-serve
```

Если `systemctl --user` не работает без входа — как администратор:
`sudo loginctl enable-linger <пользователь>`.

**Альтернатива без systemd:** `tmux new -s hermes-serve 'hermes serve --host <ip> --port 9119'`
или просто запусти в фоне и укажи в отчёте, что нет автозапуска.

### 9.4 Файрвол

Открой только входящий TCP 9119 **для локальной сети**:

```bash
# ufw (Ubuntu/Debian)
sudo ufw allow from 192.168.0.0/16 to any port 9119 proto tcp
sudo ufw status

# firewalld (Fedora/RHEL)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.0.0/16" port port="9119" protocol="tcp" accept'
sudo firewall-cmd --reload
```

Подставь подсеть под реальную из `ip -4 addr show`.

> **Никогда не делай** `allow from any` — пароль + открытый интернет
> = плохая идея. Домашняя сеть + пароль — это нормально.

### 9.5 Проверка с этого ПК (до мака)

```powershell
Invoke-WebRequest "http://<ip-сервера>:9119" -UseBasicParsing -TimeoutSec 10
```

Должен вернуть **страницу входа** (200/302/401), а не таймаут.
Таймаут = файрвол или неверный адрес.

---

## 10. Этап 8 — подключить мак

На маке нужен **macOS 13 Ventura или новее и Apple Silicon (M1/M2/M3/M4)**.
Intel-мак или старая macOS — десктоп-пакет не ставится, только CLI
(`install.sh` + `hermes desktop`).

1. Скачай Hermes Desktop с https://hermes-agent.nousresearch.com/
   (DMG → перетащи `Hermes Agent.app` в `Applications`).
2. Открой приложение.
3. **Settings → Gateways** (⌘+, затем *Gateways* в навигации слева)
   * либо кнопка-«вилка» в правом конце рейла профилей
   * либо ⌘K → набери *Gateways*.
4. В разделе **Registered gateways** нажми **Add connection**.
5. Тип: **Remote gateway**.
6. Заполни:
   - **Name** — например `Домашний сервер` (должно быть уникально).
   - **Gateway URL** — `http://<ip-сервера>:9119`
   - **Authentication** — **Session token**; при подключении откроется
     форма входа — введи имя пользователя и пароль с этапа 9.1.
7. **Save connection** → на строке нажми **Test** → дождись *Reachable*.
   Если *Connection test failed*: сеть, адрес, порт, пароль — по порядку.
8. Открой профиль — должны появиться **те же сессии, память и проекты**,
   что и раньше.

> На маке **не нужен** отдельный шлюз и не нужно ставить модели —
> мак это тонкий клиент. Telegram на маке запускать **нельзя**
> (токен занят сервером).

---

## 11. Этап 9 — чек-лист приёмки

Отметь каждый пункт в отчёте.

- [ ] `hermes --version` на сервере печатает версию
- [ ] `hermes doctor` без критичных ошибок
- [ ] Модель: `deepseek/deepseek-v4.1-flash`, провайдер `routerai`, ключ на месте
- [ ] Ответы **по-русски**
- [ ] Все 14 репозиториев склонированы, `git status` чистый
- [ ] Проект Hermes видит 15 папок
- [ ] `MEMORY.md` содержит актуальные пути сервера
- [ ] Шлюз Telegram подключён, **нет** `409 Conflict`
- [ ] Бот `@pasha344ai` отвечает в Telegram
- [ ] Windows: Scheduled Task `Hermes_Gateway` в состоянии **Disabled**
- [ ] `hermes serve` слушает `<ip>:9119` и переживает перезагрузку
- [ ] С порта входящего трафика вне локальной сети нет
- [ ] С мака: Gateway *Reachable*, открываются те же сессии
- [ ] **Ни один секрет не попал в git** (`git status` чист, архив не в репо)

---

## 12. Откат

Если перенос пошёл не так — вернуть как было:

```powershell
# На Windows
Enable-ScheduledTask -TaskName "Hermes_Gateway"
Start-ScheduledTask -TaskName "Hermes_Gateway"
```

Полное восстановление Windows из бэкапа:

```powershell
& "$env:LOCALAPPDATA\hermes\bin\hermes.exe" import "$env:USERPROFILE\Desktop\hermes-migration.zip"
```

На сервере — из точки отката, которую напечатал `hermes import`:

```bash
hermes import <ТОЧКА_ОТКАТА> --force
```

---

## 13. Если что-то пошло не так

- Секрет утёк в git → **немедленно** сообщи об этом, сгенерируй новые
  ключи в личном кабинете routerai и новый токен бота через @BotFather,
  обнови `.env` на сервере, убери историю git.
- `409 Conflict` в Telegram → два шлюза слушают один токен. Выключай
  по инструкции 8.1.
- Мак не коннектится → `Test` в Settings → Gateways покажет, какая
  нога (HTTP или WebSocket) падает; обычно файрвол или неверный IP.
- Модель не отвечает → `hermes doctor`, затем
  `grep -c '^OPENROUTER_API_KEY=.' ~/.hermes/.env` (без вывода значения).
- Модель отвечает по-английски → проверь `SOUL.md` и
  `hermes config get display.language`, затем `/new` в чате.

---

## Что НЕ входит в задачу

- Не удалять Hermes с Windows-ПК (только выключить автозапуск шлюза).
- Не менять бота и не создавать новых ботов.
- Не трогать содержимое 14 репозиториев.
- Не настраивать доступ извне домашней сети (Tailscale, проброс портов) —
  мак дома, это отдельная задача на потом.
- Не обновлять Hermes до новой версии в рамках переноса.
