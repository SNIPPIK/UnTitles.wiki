
# VoiceConnection

`VoiceConnection` — это ключевой компонент системы WatKLOK, отвечающий за установку и поддержание голосового соединения с серверами Discord. Он обеспечивает взаимодействие через протоколы Voice Gateway v8, RTP/UDP, SRTP, и управляет всеми необходимыми задачами: подключением, отключением, отправкой пакетов, восстановлением и шифрованием.

---

## 🚀 Основные возможности

- Поддержка Voice Gateway v8 и v10
- Прямой контроль UDP и RTP-пакетов
- Шифрование голосовых пакетов через SRTP / DAVE
- Поддержка reconnection и переинициализации
- Интеграция с циклической системой `BaseCycle`
- Работа с SILENT_FRAME для паузы
- Расширяемый механизм подключения с трибунами, RTC state, IP discovery
- Поддержка DAVE (Discord Audio Voice Encryption) — при наличии

---

## 🧠 Архитектура и Потоки

- `VoiceConnection` включает в себя:
  - `WebSocket`: связь с Voice Gateway
  - `UDP Socket`: для отправки аудио RTP-пакетов
  - `Encryptor`: SRTP/DAVE-шифрование пакетов
  - `LifecycleManager`: контроль над состояниями подключения
  - `PacketScheduler`: контроль частоты отправки пакетов и SILENT_FRAME
  - `EpochManager`: при использовании DAVE

- Состояния подключения:
  - `idle` → `connecting` → `ready`
  - В случае обрыва: `disconnected` → `reconnecting` или `destroyed`

---

## 🔐 Шифрование

- Используется SRTP (XSalsa20-Poly1305, libsodium)
- При включённой DAVE поддержке — MLS-базированное шифрование
- Переключение `prepareTransition()` → `executeTransition()` → `commit()`
- Поддержка внешнего отправителя и передач ключей

---

## 🔄 Обработка событий

- `on("state")`: смена состояния (connecting, ready, disconnected)
- `on("error")`: ошибки WebSocket или UDP
- `on("trace")`: трассировка внутренней логики (при debug)
- `on("packet")`: отправка RTP пакета

---

## 📦 Пример использования

```ts
const connection = new VoiceConnection(guildId, channelId);

connection.on("state", (state) => {
  console.log(`Voice state changed: ${state}`);
});

connection.on("ready", () => {
  console.log("Voice connection is ready!");
  connection.packet = SILENT_FRAME; // Отправка тишины
});
```

---

## ⚙️ Особенности

- Все пакеты проходят через внутреннюю очередь с учётом времени (`BaseCycle`)
- Если плеер не активен → голосовое соединение не грузит ресурсы
- Используется `SILENT_FRAME` при паузе или отсутствии активности
- UDP уничтожается при перезапуске для избежания утечек
- TLS 1.3 в `httpsClient` при необходимости

---

## 🔧 DAVE-поддержка

- Активируется автоматически при наличии `@snazzah/davey`
- Обеспечивает сквозное MLS-шифрование (DAVE v0/v1)
- Режим passthrough и external sender
- Обновление key package, welcome, proposals
- Автоматический `reinit()` при переходе пользователей
