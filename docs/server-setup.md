# Конфигурация виртуальной машины devops-vm

Документ описывает конфигурацию сервера после практической работы № 5 и порядок её
восстановления со снимка `01-clean-install`. Команды выполняются по порядку сверху вниз.

Обозначения: **[Mac]** — терминал хостовой системы, **[VM]** — терминал сервера.

---

## 1. Параметры машины

| Параметр | Значение |
|---|---|
| Средство виртуализации | Parallels Desktop (macOS, Apple Silicon) |
| Гостевая ОС | Ubuntu Server 24.04 LTS, ARM64 (aarch64) |
| Имя узла / FQDN | `devops-vm` / `devops-vm.devops.local` |
| Оперативная память | 4096 мб |
| Количество ядер | 2 |
| Объём диска | 64 ГБ |
| Пакеты при установке | OpenSSH server; featured snaps не выбирались |

## 2. Сетевые интерфейсы

| Интерфейс | Тип адаптера | Адрес | Назначение |
|---|---|---|---|
| `enp0s5` | Parallels Shared Network | `10.211.55.6/24` (DHCP) | Выход в Интернет (NAT) и прямой доступ с Mac |
| `lo` | loopback | `127.0.0.1/8` | Локальные службы |

Shared Network в Parallels совмещает роли адаптеров NAT и Host-only из методических
указаний (VirtualBox), поэтому второй адаптер не требуется.

Проверка адреса после отката (адрес выдаётся по DHCP и теоретически может измениться):

```bash
# [VM] в консоли Parallels
ip -brief address
```

Если адрес изменился — обновить его в `/etc/hosts` и `~/.ssh/config` на Mac (разделы 3 и 4).

## 3. Правило проброса портов

Проброс портов **не используется**: в Shared Network Mac обращается к адресу
`10.211.55.6` напрямую.

| Порт хоста | Порт гостя | Примечание |
|---|---|---|
| — | 22 → 2222 | SSH-сервер переведён на порт 2222 (раздел 5) |

Файлы на Mac, которые **не затрагиваются** откатом снимка и уже готовы:

- ключевая пара `~/.ssh/devops_vm` и `~/.ssh/devops_vm.pub`;
- `~/.ssh/config`:

  ```
  Host devops
      HostName 10.211.55.6
      Port 2222
      User devops
      IdentityFile ~/.ssh/devops_vm
      IdentitiesOnly yes
  ```

- запись в `/etc/hosts` на Mac: `10.211.55.6   devops.local`.

## 4. Учётные записи

| Пользователь | Группы | Способ аутентификации | Назначение |
|---|---|---|---|
| `student` | `student`, `sudo` | пароль (только в консоли VM после hardening) | создан при установке |
| `devops` | `devops`, `sudo` | ключ `devops_vm` (ed25519), пароль только для `sudo` | администрирование и деплой |
| `root` | — | вход запрещён | — |

Пароли в документе не хранятся.

**Восстановление.** Сразу после отката SSH работает на порту 22 и принимает пароль:

```bash
# [Mac]
ssh student@10.211.55.6
```

```bash
# [VM] под student
sudo adduser devops            # задать пароль, остальные поля — Enter
sudo usermod -aG sudo devops
groups devops                  # ожидается: devops : devops sudo
```

```bash
# [Mac] в новой вкладке — разместить открытый ключ (порт пока 22)
ssh-copy-id -i ~/.ssh/devops_vm.pub devops@10.211.55.6
ssh -i ~/.ssh/devops_vm devops@10.211.55.6     # должен войти без пароля
```

## 5. Служба SSH

- Файл конфигурации: `/etc/ssh/sshd_config.d/99-hardening.conf`
  (основной `/etc/ssh/sshd_config` не изменяется, копия — `/etc/ssh/sshd_config.backup`).
- Служба запускается через `ssh.service`, активация по сокету (`ssh.socket`) отключена,
  иначе порт остаётся 22.

| Директива | Значение |
|---|---|
| Port | 2222 |
| PermitRootLogin | no |
| PasswordAuthentication | no |
| PubkeyAuthentication | yes |
| PermitEmptyPasswords | no |
| MaxAuthTries | 3 |
| LoginGraceTime | 30 |
| AllowUsers | devops |
| X11Forwarding | no |
| ClientAliveInterval | 300 |
| ClientAliveCountMax | 2 |

**Восстановление** (в сессии из раздела 4; сессию НЕ закрывать до проверки):

```bash
# [VM]
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
Port 2222

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30

AllowUsers devops

X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

# 50-cloud-init.conf содержит "PasswordAuthentication yes" и читается раньше 99-го — закомментировать
grep -r "PasswordAuthentication" /etc/ssh/sshd_config.d/ /etc/ssh/sshd_config
sudo sed -i 's/^PasswordAuthentication yes/#&/' /etc/ssh/sshd_config.d/50-cloud-init.conf 2>/dev/null

sudo sshd -t && echo "Конфигурация корректна"
sudo sshd -T | grep -Ei "^(port|permitrootlogin|passwordauthentication|maxauthtries|allowusers)"

sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
sudo systemctl restart ssh
sudo ss -tlnp | grep sshd      # ожидается 0.0.0.0:2222
```

Проверка в **новой** вкладке, старую не закрывать:

```bash
# [Mac]
ssh devops                     # успех, без пароля
```

Если вход прошёл — старую сессию можно закрыть и дальше работать через `ssh devops`.

## 6. Правила межсетевого экрана

| Параметр | Значение |
|---|---|
| Политика входящего трафика | deny |
| Политика исходящего трафика | allow |
| 2222/tcp | LIMIT — SSH (блокировка при 6+ подключениях за 30 с) |
| 80/tcp | ALLOW — HTTP (для ПР № 6) |
| 443/tcp | ALLOW — HTTPS (для ПР № 6) |
| Журналирование | medium, `/var/log/ufw.log` |

Правило для 2222 создаётся **до** `ufw enable`. `ufw allow ssh` не использовать —
оно открывает порт 22 из `/etc/services`, а не 2222.

**Восстановление:**

```bash
# [VM] через ssh devops
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 2222/tcp comment 'SSH rate-limited'
sudo ufw allow 80/tcp  comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw --force enable
sudo ufw logging medium
sudo ufw status verbose
```

Проверка: в новой вкладке Mac снова выполнить `ssh devops`.

### Доменное имя узла

```bash
# [VM]
sudo hostnamectl set-hostname devops-vm
sudo sed -i 's/^127.0.1.1.*/127.0.1.1 devops-vm.devops.local devops-vm/' /etc/hosts
hostname -f                    # ожидается devops-vm.devops.local
```

## 7. Снимки состояния

| Снимок | Дата и время | Состояние |
|---|---|---|
| `01-clean-install` | 08.10.2026 10:34 | ОС установлена и обновлена, пользователь `student`, SSH на 22 |
| `02-keys-configured` | 08.10.2026 11:03 | Пользователь `devops`, вход по ключу, `~/.ssh/config` на Mac |
| `03-ssh-hardened` | 08.10.2026 11:44 | SSH на 2222, root и пароли запрещены |

UFW и доменное имя настроены после `03-ssh-hardened` и в снимки не входят.

## Итоговая проверка

```bash
# [Mac]
scp scripts/audit.sh devops:~/audit.sh
ssh -t devops '~/audit.sh; echo "Код возврата: $?"'    # ожидается 0
ssh devops.local -p 2222 -i ~/.ssh/devops_vm -l devops 'hostname -f'
```

## 10. Ansible

Проект расположен в каталоге `ansible/` репозитория. Управляющий узел — Mac, управляемый — Ubuntu 24.04 на VM. Адрес VM в сети Parallels — `10.211.55.6`.

Для первого запуска используется `inventory/bootstrap.ini` с пользователем `student`. Ключ для него предварительно установлен через `ssh-copy-id`, пароль sudo вводится интерактивно. Дальнейшие запуски используют `inventory/prod.ini`, пользователя `devops` и ключ `~/.ssh/devops_vm`.

Роль `base` устанавливает Docker и зависимости, `ssh` настраивает пользователя, ключ и UFW, `nginx` публикует обратный прокси, `app` загружает образ и запускает контейнер. VM использует ARM64, а учебный образ из ПР № 10 собран для AMD64, поэтому установлены `qemu-user-static` и `binfmt-support`, а платформа контейнера задана как `linux/amd64`.

Образ — `ghcr.io/statiqq-dev/devops-ci-app`, проверенный SHA — `2b475ca965e0606ab32342a8665cee3f1293fc2c`. Приложение слушает порт 5000 только на `127.0.0.1`, снаружи доступно через Nginx на порту 80. Проверка — `/health`.

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-become-pass
ansible-playbook site.yml
ansible-playbook verify.yml
curl --fail http://10.211.55.6/health
```

`verify.yml` проверяет действующие настройки SSH, состояние контейнера и ответ приложения без изменений на VM.
