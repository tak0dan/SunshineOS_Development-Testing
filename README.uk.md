[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# Sunshine OS — розробка, тестування та аудит

Цей репозиторій містить артефакти тестування розробки Sunshine OS: звіти аудиту,
результати тестів у живих VM, журнали, знімки екрана, ідеї для тестів і прототип
**Sunshine Evolution Engine**.

Зміни коду публікуються у власних репозиторіях:
- `tak0dan/SunshineOS` — збірка ОС, інструменти та джерело конфігурації
- `tak0dan/sunshineos-site` — вебсайт (включно з галереєю релізів)

## Вміст

- `reports/source-audit.md` — аудит вихідного коду репозиторію ОС і сайту лише для читання (знахідки з доказами у форматі файл:рядок).
- `reports/live-test-plan.md` — покроковий план перевірки у живій VM і результати.
- `reports/update-hang-investigation.md` — чому `sunshine-update` ніби зависає на «Apps you chose» і чому нову анімацію не було доставлено.
- `reports/evolution-engine-breakfix-cycle.md` — 11 справжніх циклів «зламалося / виправили», знайдених тестами та живою VM, кожен із регресійним тестом.
- `evolution-engine/` — рушій міграції цільового стану, що приводить і стару Sunshine OS, і чистий Arch до поточної Sunshine OS однією реалізацією.
- `logs/download/` — журнали завантаження ISO (curl + aria2).
- `evidence/screenshots/` — знімки GRUB, завантаження, SDDM, застосунку Welcome і термінала з VM аудиту.

## ISO для тестування з неперервним оновленням

`iso-rolling/` збирає ISO Sunshine OS у Docker з найновіших вихідних кодів розробки та перевіряє її завантаження в QEMU. Стабільний канал тестування —
`docker/` у репозиторії SunshineOS.

## Sunshine Evolution Engine

Запускайте з `evolution-engine/`:

```
python3 -m unittest discover -s tests -v   # 317 tests
python3 src/engine.py --root fixtures/clean-arch --plan
python3 src/engine.py --root / --check
python3 src/engine.py --root / --apply --dry-run \
  --state-root /tmp/eve-state --decide desktop-profile=hyprland
```

П'ять принципів, задокументованих у `evolution-engine/docs/ARCHITECTURE.md`:

1. **Збіжність до цільового стану** — машина порівнюється з декларативною ціллю; застосовується лише різниця.
2. **Виявлення можливостей** — факти спостерігаються з явною впевненістю, а низька впевненість ніколи не дозволяє руйнівних дій.
3. **Еволюційні компоненти** — кожен компонент оголошує схему, життєвий цикл і залежності та планується незалежно.
4. **Декларативні плани перетворення** — типізовані операції утворюють DAG залежностей з контрольними точками та маркерами ідемпотентності.
5. **Збереження upstream Arch** — сторонні пакети та конфігурація користувача ніколи не замінюються мовчки.

Додаткова документація: `docs/SECURITY.md` (модель довіри/привілеїв/загроз) і
`docs/TESTING.md` (фікстури та стратегія тестування).

Поточний результат: усі три фікстури та жива VM завершують повний пробний запуск
без жодної невдалої операції. Див. `reports/evolution-engine-breakfix-cycle.md`.

## VM аудиту

- Назва: `SunshineOS-Audit`, графічний інтерфейс видно у VirtualBox.
- ISO: `SunshineOS_13.4.7.1.6_Release_2026-11-19.iso`, SHA-256 `fca813a623eada74a2f15ff5295082c87eae37fd014016c1c6f90bd01d453a97`.
- Керування: NAT SSH `127.0.0.1:2222`, VNC `127.0.0.1:5901` (пароль — в англійському README), послідовний TCP `55123`, guest control VirtualBox.
- Облікові дані: користувач `sunshine`, пароль — в англійському README (також для sudo). Guest control має працювати від `sunshine`; вхід `root` через guest-control недоступний.
- Приклад guest control:

```
VBoxManage guestcontrol SunshineOS-Audit run --username sunshine --password PASSWORD \
  --exe /bin/bash -- -c 'echo PASSWORD | sudo -S -p "" pacman -Q | wc -l'
```

- Інструменти доставляються підписаним релізом через `sunshine-toolsync`; саме надсилання вихідного коду встановлені інструменти не оновлює. Версія встановлених інструментів наприкінці цього циклу: `2026.11.20.4`.
