## ai_install_betelgeuse.yml
Изолированная установка движка инференса Betelgeuse из официального релиза GitHub в `/opt/betelgeuse`.

**Переменные:**
- `betelgeuse_install_dir`: `/opt/betelgeuse`
- `betelgeuse_version`: `""` (по умолчанию `latest`, можно зафиксировать конкретный тег, например `"0.10.1"`)
- `betelgeuse_force_reinstall`: `false`

**Команды запуска:**
```bash
# Пробный прогон (dry-run)
ansible-playbook ai_install_betelgeuse.yml --check --diff -K

# Применение изменений
ansible-playbook ai_install_betelgeuse.yml -K
```
