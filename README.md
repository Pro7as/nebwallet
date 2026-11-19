# NEB Wallet for Windows — Кошелёк NEB для Windows

**[English](#english) · [Русский](#русский)**

---

## English

Desktop wallet for **NEB (Neural Engine Byte)** for Windows 10/11 x64. One file, no installation, no browser.

### Features
- **Overview** — available balance, maturing block rewards (100 blocks), pending transfers.
- **Send** — to a `neb1…` address (typos are caught by the checksum), an amount or "All", fee 0.0001 NEB by default. Every transfer is confirmed with your password.
- **Receive** — your address, QR code and the address *lock* for `neb-node --miner-lock`.
- **History** — rewards, incoming and outgoing transfers; **Address book**.
- **Your keys stay with you.** The key file is in the format of the official `neb-wallet` (Argon2id + XChaCha20-Poly1305) and lives in `%APPDATA%\neb-wallet\wallet.txt`. The password is never stored; the key is decrypted only to sign a transfer.
- Transfers are byte-for-byte identical to those of the official `neb-wallet` 1.0.1.
- The wallet reads the blocks itself and checks every one (header hash, link to the previous block, body root).

### Getting started
1. Download `NEBWallet.exe` from [Releases](../../releases) and run it. Windows may show a SmartScreen warning because the file is not code-signed: **More info → Run anyway**.
2. Choose one:
   - **New key** — set a password (8+ characters) and save the backup copy the wallet offers;
   - **wallet.txt** — open a key file of the official `neb-wallet` with its password;
   - **Secret key** — 64 hex characters and a new password.
3. The first sync reads the whole chain, about 1–2 minutes; after that only new blocks.

**Back up `wallet.txt` and remember the password — without them the coins cannot be recovered.**

### Node
By default the wallet uses the project's public node `https://neuralenginebyte.org/rpc`. Your own node: **Wallet → Settings → Node** (an `https://` address, or `http://127.0.0.1:…` for a node on this computer).

### Network rules worth knowing
- A block reward can be spent after 100 blocks (~100 minutes).
- Change from a transfer can be spent after it is confirmed (~1 minute).
- At most 255 coins (inputs) per transfer.

### Self-test
`NEBWallet.exe --selftest result.json` — checks the crypto core, QR, window and the node connection, and writes the result to JSON.

### Verify the download
SHA-256 of `NEBWallet.exe` is in the release notes and in `SHA256SUMS`: `certutil -hashfile NEBWallet.exe SHA256`.

---

## Русский

Настольный кошелёк **NEB (Neural Engine Byte)** для Windows 10/11 x64. Один файл, установка не нужна, браузер не нужен.

### Возможности
- **Обзор** — доступно, созревающие награды за блоки (100 блоков), переводы в ожидании.
- **Отправить** — на адрес `neb1…` (опечатка ловится контрольной суммой), сумма или «Всё», комиссия по умолчанию 0,0001 NEB. Каждый перевод подтверждается паролем.
- **Получить** — ваш адрес, QR-код и *lock* адреса для `neb-node --miner-lock`.
- **История** — награды, получения и отправки; **Адресная книга**.
- **Ключи только у вас.** Файл ключей — в формате официального `neb-wallet` (Argon2id + XChaCha20-Poly1305), лежит в `%APPDATA%\neb-wallet\wallet.txt`. Пароль нигде не хранится; ключ расшифровывается только в момент подписи перевода.
- Переводы побайтно совпадают с официальным `neb-wallet` 1.0.1.
- Кошелёк сам читает блоки и проверяет каждый (хеш заголовка, сцепка с предыдущим, корень тела).

### Начало работы
1. Скачайте `NEBWallet.exe` из раздела [Releases](../../releases) и запустите. Windows может показать предупреждение SmartScreen — у файла нет цифровой подписи: **Подробнее → Выполнить в любом случае**.
2. Выберите:
   - **Новый ключ** — задайте пароль (от 8 знаков) и сохраните копию файла, которую предложит кошелёк;
   - **wallet.txt** — откройте файл ключей официального `neb-wallet` с его паролем;
   - **Секретный ключ** — 64 hex-знака и новый пароль.
3. Первая синхронизация читает всю цепь — около 1–2 минут; дальше только новые блоки.

**Сохраните копию `wallet.txt` и запомните пароль — без них монеты не вернуть.**

### Узел
По умолчанию кошелёк работает через открытый узел проекта `https://neuralenginebyte.org/rpc`. Свой узел: **Кошелёк → Настройки → Узел** (адрес `https://…` или `http://127.0.0.1:…` для узла на этом компьютере).

### Правила сети, которые стоит знать
- Награду за блок можно потратить через 100 блоков (~100 минут).
- Сдачу с перевода — после его подтверждения (~1 минута).
- Не больше 255 монет (входов) в одном переводе.

### Самопроверка
`NEBWallet.exe --selftest result.json` — проверяет криптографию, QR, окно и связь с узлом, итог пишет в JSON.

### Проверка файла
SHA-256 файла `NEBWallet.exe` — в описании выпуска и в `SHA256SUMS`: `certutil -hashfile NEBWallet.exe SHA256`.
