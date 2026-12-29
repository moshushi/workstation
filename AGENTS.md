# Правила разработки Ansible-плейбуков (Arch Linux)

Репозиторий содержит декларативные плейбуки для локальной рабочей станции Arch Linux (`hosts: localhost`, `connection: local`).

## 1. Стиль и соглашения репозитория
* **Язык и структура:** Пиши новые плейбуки на **русском языке** (имена play и task) по образцу `ai_*.yml`, игнорируя упрощённый стиль старых файлов `aur_*.yml`.
* **Именование файлов:**
  * `ai_*.yml` — AI-инструменты, модели, серверы инференса (`llama.cpp`, `llama-swap`, `herdr`).
  * `setup_arch_*.yml` — системные компоненты и софт из официальных репозиториев.
  * `aur_*.yml` — одиночные пакеты из AUR.

## 2. Разделение прав и модули
* **Системные задачи:** Пакеты (`community.general.pacman`), сервисы (`ansible.builtin.systemd`), каталоги в `/etc`, `/opt`, `/usr/local` выполняются с `become: true`.
* **Пакеты AUR:** Устанавливаются **только** через `kewlfft.aur.aur` от имени `aur_builder`:
  ```yaml
  kewlfft.aur.aur:
    name: "{{ target_pkg }}"
    use: "{{ aur_helper | default('auto') }}"
    state: present
  become: true
  become_user: "{{ aur_user | default('aur_builder') }}"
  ```
  * **Правила работы с AUR:**
    * Никогда не используй выдуманную команду `aur search` и не проверяй наличие пакета через `pacman -Ss` — модуль `kewlfft.aur.aur` сам проверяет наличие и ставит пакет.
    * Если существует бинарная сборка `*-bin` (например, `herdr-bin`, `llama-swap-bin`), по умолчанию выбирай её вместо сборки из исходников.
    * Всегда указывай `become: true` рядом с `become_user`, если `become: true` не задан на уровне всего play.
* **Сборка из исходников (C++/CUDA):** Собирать строго от `aur_builder`, ограничивая параллелизм (`-j 8`, чтобы не переполнить 32 ГБ RAM при LTO) и указывая архитектуру GPU `CMAKE_CUDA_ARCHITECTURES="86"` (RTX 3060).
* **Локальный пользователь:** Для задач в `/home/<user>` определяй пользователя через факт `resolved_local_user` (см. шаблон ниже).

## 3. Идемпотентность и запрет на лишний поиск
* **Повторный прогон:** Плейбук должен давать `changed=0` при повторном запуске.
* **Модули вместо shell:** Избегай `shell`/`command`, если есть профильный модуль (`pacman`, `systemd`, `template`, `copy`, `lineinfile`, `file`, `ansible.posix.acl`). Если `command` неизбежен:
  * Для команд чтения/проверки ставь `changed_when: false`.
  * Для команд настройки/интеграции обязательно проверяй текущее состояние заранее (`stat` или `command` со статусом) и запускай изменение только через `when:`, задавая точное условие `changed_when`.
* **Без поиска в интернете:** Не изучай исходный код внешних утилит на GitHub/в сети, если известны CLI-команды.
* **Конфиги и права:**
  * Конфиги в `/etc` — через `template` (`*.j2`) с пометкой `# Managed by Ansible` и `notify` на handler.
  * Файлы в `~/.config/` (под управлением `chezmoi`) не перезаписывай напрямую без согласования.
  * Доступ системных сервисов к `/home/<user>` — только через точечные `ansible.posix.acl` (`--x` на родительские папки, `rx` на файлы), без смены владельца.
* **Переменные:** Общие списки пакетов и моделей — в `group_vars/all.yml`, параметры одного плейбука — в его секции `vars:`.
* **Самопроверка:** В конце плейбука обязателен блок валидации (`--version`, `systemd` статус или `ansible.builtin.uri`) с выводом результата через `debug`.

## 4. Эталонный шаблон нового плейбука
Используй эту структуру как основу, не читая другие файлы репозитория:

```yaml
---
- name: Установка и настройка <утилиты> на Arch Linux
  hosts: localhost
  connection: local
  gather_facts: true

  vars:
    aur_user: aur_builder
    aur_helper: auto
    target_pkg: <package-name-bin>

  tasks:
    - name: Определить текущего непривилегированного пользователя
      ansible.builtin.set_fact:
        resolved_local_user: "{{ lookup('env', 'SUDO_USER') if (ansible_facts['user_id'] == 'root' and lookup('env', 'SUDO_USER') | length > 0) else (pc_user | default(ansible_facts['user_id'])) }}"

    - name: Установить {{ target_pkg }} из AUR
      kewlfft.aur.aur:
        name: "{{ target_pkg }}"
        use: "{{ aur_helper }}"
        state: present
      become: true
      become_user: "{{ aur_user }}"

    - name: Проверить установленную версию
      ansible.builtin.command: <bin> --version
      register: version_out
      changed_when: false

    - name: Вывести итоговую версию
      ansible.builtin.debug:
        msg: "{{ version_out.stdout_lines }}"
```

## 5. Строгий регламент работы агента
1. **Обязательная проверка синтаксиса:** Сразу после создания или правки любого `.yml` или `.j2` **ты обязан сам выполнить** через `shell` перед ответом пользователю:
   ```bash
   ansible-playbook <playbook>.yml --syntax-check
   ```
2. **Документация перед ответом:** Кратко зафиксируй назначение нового плейбука, его переменные и команду запуска в `README.md`.
3. **Запуск плейбуков с `sudo` (`become: true`):** В неинтерактивной оболочке OpenCode нет TTY для ввода пароля `sudo` (`sudo: a password is required`). Не пытайся запускать плейбуки с `become: true` самостоятельно — после проверки синтаксиса выдай пользователю готовые команды с флагом `-K` (`--ask-become-pass`):
   ```bash
   # Пробный прогон (dry-run)
   ansible-playbook <playbook>.yml --check --diff -K

   # Применение изменений
   ansible-playbook <playbook>.yml -K
   ```
4. **Запрет на боевой запуск:** Никогда не запускай `ansible-playbook` без `--check` самостоятельно без явного подтверждения пользователя.
