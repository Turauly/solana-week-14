# Неделя 14 · Capstone build week — Liquidity Vault (вариант А)

**Сайт (devnet):** https://turauly.github.io/solana-week-14/ · RPC-дашборд: https://turauly.github.io/solana-week-14/dashboard.html

Итоговый продукт: учебный DeFi-vault на Solana, которым можно пользоваться **без терминала**.

Пользователи вносят токен A в общий «котёл» и получают share-токены — долю. Администратор меняет
токены через Raydium и размещает их в CLMM-позиции, где они зарабатывают комиссии. Пользователь
сжигает share и забирает свою долю вместе с доходом. Деньгами владеет PDA программы — администратор
управляет стратегией, но забрать токены себе не может.

## Веб-интерфейс

[`app/`](app/) — React + Vite + Solana wallet-adapter (Phantom / Solflare в режиме **devnet**):

- **Пользователь:** подключение кошелька, баланс токена A, свои share и их стоимость, сколько всего в vault, цена 1 share, кнопки **«Внести»** и **«Вывести»**, статус транзакции со ссылкой на Explorer.
- **Страница администратора** (видна только кошельку админа): обмен A→B и B→A, открыть позицию (±%), собрать комиссии, закрыть позицию.
- **RPC-дашборд** ([`/dashboard.html`](app/dashboard.html)): балансы, токены, транзакции, активность программ.

```bash
cd app && npm install && npm run dev    # http://localhost:5173
```

## Адреса в devnet

| Что | Адрес |
|---|---|
| Программа | [`BtVPg6QESSwC4MBzWLYmwQsqK9ux4isyypX2RboUDuer`](https://explorer.solana.com/address/BtVPg6QESSwC4MBzWLYmwQsqK9ux4isyypX2RboUDuer?cluster=devnet) |
| VaultState | [`A3avaRMHCbipxyw2jajvxEab3Qp3EdP4LK4BgCBSdWtc`](https://explorer.solana.com/address/A3avaRMHCbipxyw2jajvxEab3Qp3EdP4LK4BgCBSdWtc?cluster=devnet) |
| Токен A / Токен B | [`BKYCbW…`](https://explorer.solana.com/address/BKYCbWsRhUqUBescSoGn2dJ3nJTffJpvcqr1DRue13z8?cluster=devnet) / [`6SKfqk…`](https://explorer.solana.com/address/6SKfqkkpFgDquYESaZWgHHTDuxySmL2SX7j8JaswtUsE?cluster=devnet) |
| CLMM-пул Raydium | [`CSWmAwNr5t2qd3G4tBmXspPZ2dHjb6GsytyQFwBtS7SQ`](https://explorer.solana.com/address/CSWmAwNr5t2qd3G4tBmXspPZ2dHjb6GsytyQFwBtS7SQ?cluster=devnet) |

Полная схема аккаунтов, все инструкции и все транзакции недель 8–13 — в [`PROJECT.md`](PROJECT.md).

## Чек-лист готовности

- [x] Программа в devnet, адрес указан в README.
- [x] Все действия работают в devnet (транзакции в [`PROJECT.md`](PROJECT.md)); интерфейс читает данные vault из devnet.
- [ ] Перед сдачей: пройти «Внести» / «Вывести» в интерфейсе со своим Phantom (devnet).
- [x] В репозитории нет ключей и seed-фраз (`.gitignore`: `*keypair*.json`, `id.json`, `.env*`, `target/`).
- [x] Коммиты участника: Мухаммаддин Тураұлы.

## Команда

| Участник | Что сделал |
|---|---|
| Мухаммаддин Тураұлы | Весь проект (индивидуально): программа на Anchor (vault, share-токены, депозит/вывод, CPI в Raydium CLMM), тесты, скрипты и прогон в devnet, веб-интерфейс с панелью администратора, README |

## Как запустить

Сборка — в WSL Ubuntu (Anchor под Windows работает плохо). Инструменты: Rust, Solana CLI 2.1.21, Anchor CLI 0.31.1, Node 22.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
sh -c "$(curl -sSfL https://release.anza.xyz/v2.1.21/install)"
cargo install --git https://github.com/coral-xyz/anchor --tag v0.31.1 anchor-cli --locked
solana-keygen new -o ~/.config/solana/id.json   # кошелёк живёт в WSL, не в репозитории
solana config set --url devnet
```

```bash
npm install
anchor build
anchor test                                   # тесты на локальном валидаторе
anchor deploy --provider.cluster devnet       # деплой в devnet (нужно ~2.5 devnet SOL)
```

Devnet SOL: https://faucet.solana.com (вход через GitHub поднимает лимит) или `bash scripts/get-devnet-sol.sh`.

> Если `anchor build` ругается на `edition2024`: lock-файл должен быть собран под rustc 1.79
> (platform-tools Solana 2.1): `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo generate-lockfile && cargo update -p blake3 --precise 1.5.5`.

Ключи и seed-фразы в репозиторий не попадают (`.gitignore`). Работаем только в localnet / devnet.
