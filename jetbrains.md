### Инструкция по настройке SSH SOCKS-прокси для работы с JetBrains (Windows, Linux, Mac)

#### **Для Windows (через PuTTY)**

1. **Откройте PuTTY**.

2. В разделе **Session**:
   - В поле **Host Name** введите: `user@host` (замените `user` на ваше имя пользователя, а `host` на адрес сервера).
   - Порт: `22`.

3. Перейдите в **Connection** → **SSH** → **Tunnels**:
   - В поле **Source Port** введите: `8080`.
   - Выберите **Dynamic** и нажмите **Add**.

4. Вернитесь в **Session**:
   - В поле **Saved Sessions** введите имя, например, `SSH Proxy`.
   - Нажмите **Save**, чтобы сохранить подключение.

5. Нажмите **Open** для подключения. Авторизация произойдет автоматически через ваш ключ SSH.

#### **Для Linux/Mac (через терминал)**

1. Откройте терминал.

2. Введите команду:

   ```bash
   ssh -D 8080 user@host
   ```

   - Замените `user` на ваше имя пользователя, а `host` на адрес сервера.
   - Оставьте терминал открытым для работы прокси.

---

#### **Настройка JetBrains IDE** (для всех платформ)

1. Откройте JetBrains IDE.

2. Перейдите в `File` → `Settings` → `Appearance & Behavior` → `System Settings` → `HTTP Proxy`.

3. Выберите **Manual proxy configuration**:
   - **Host**: `localhost`
   - **Port**: `8080`.
   - Тип прокси: **SOCKS**.

4. Нажмите **OK**.

Теперь JetBrains IDE будет подключаться через SSH SOCKS-прокси.