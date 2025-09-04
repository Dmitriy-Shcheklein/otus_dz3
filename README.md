1. Запускаем приложение, смотрим метрики на дашборде
<p align="center">
<img width="400px" src="./screenshots/Graphana.png" alt="qr"/>
</p>
2. Имитируем ошибки для срабатывания алертов
<p align="center">
<img width="400px" src="./screenshots/2 firing.png" alt="qr"/>
</p>
3. Смотрим, что аплерты появились в alertManager
<p align="center">
<img width="400px" src="./screenshots/2 alert manager.png" alt="qr"/>
</p>
4. Отключаем приложение и смотрим сработку третьего алерта
<p align="center">
<img width="400px" src="./screenshots/Graphana target down.png" alt="qr"/>
<img width="400px" src="./screenshots/alertmanager target down.png" alt="qr"/>
</p>
5. Проверяем, что инфа по алертам приходит в echo (необходимо в docker-compose для echo установить переменную LOG_HTTP_BODY)
<p align="center">
<img width="400px" src="./screenshots/echo_logs_example.png" alt="qr"/>
</p>