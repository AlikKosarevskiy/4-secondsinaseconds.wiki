роанализируй внимательно!! мой raspberry pi OS имеет game@raspberrypi:~$ ls /etc/xdg/lxsession/rpd-x
autostart  desktop.conf
game@raspberrypi:~$ 

Отлично, значит у тебя уже есть папка rpd-x и файл autostart. Это идеальное место для автозагрузки программ, потому что Raspberry Pi OS с рабочим столом Raspberry Pi Desktop (rpd-x) использует именно этот файл при старте GUI.

Что это значит для тебя:

Файл autostart уже существует, значит тебе не нужно создавать папку — просто добавляем свою программу в конец файла.

Строки в autostart должны начинаться с @, чтобы программа стартовала вместе с сессией.

Чтобы дождаться полной загрузки GUI и избежать проблем с pygame и DISPLAY=:0, лучше запускать скрипт через небольшой задержкой в launcher.sh.

Пример изменения /etc/xdg/lxsession/rpd-x/autostart (можно скопировать в конец файла):

@/home/game/gamepi/launcher.sh


launcher.sh:

#!/bin/bash
sleep 30               # ждем загрузку GUI
export DISPLAY=:0
/usr/bin/python3 /home/game/gamepi/7.py


И не забудь:

chmod +x /home/game/gamepi/launcher.sh


💡 Особенности:

Файл autostart работает только для GUI-пользователя, в твоем случае game.

sleep 30 можно увеличить, если программа стартует раньше, чем полностью поднялся X-сервер.

Так как autostart запускается в контексте GUI, переменная DISPLAY уже обычно установлена, но прописать export DISPLAY=:0 безопасно.

Если хочешь, я могу написать готовый полный файл autostart для твоего пользователя, который сразу подхватит все, включая ленту ws2812 и pygame на дисплее.

Для автозапуска через LXDE autostart, sudo без пароля можно настроить:

sudo visudo


Добавить строку:

game ALL=(ALL) NOPASSWD: /usr/bin/python3 /home/game/gamepi/7.py


Тогда в launcher.sh можно просто:

sudo /usr/bin/python3 /home/game/gamepi/7.py
