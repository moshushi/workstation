## ai_betelgeuse.yml
Установка и настройка betelgeuse из AUR

**Переменные:**
- `target_pkg`: betelgeuse
- `aur_user`: aur_builder
- `aur_helper`: auto

**Команды запуска:**
```bash
# Пробный прогон (dry-run)
ansible-playbook ai_betelgeuse.yml --check --diff -K

# Применение изменений
ansible-playbook ai_betelgeuse.yml -K
```