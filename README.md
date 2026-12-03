<div align="center">
  <img src="screenshots/keeper-icon.png" width="104" height="104" alt="Иконка Keeper">
  <h1>Keeper</h1>
  <p>Личный и семейный учёт денег</p>
  <p>Записывайте расходы за пару касаний, следите за счетами и планируйте платежи.</p>
  <p><a href="https://github.com/Wumurt/keeper-of-the-money-releases/releases/latest"><strong>Скачать APK для Android</strong></a> · <a href="demo/keeper-demo.json">Демобэкап JSON</a></p>
</div>

<p align="center">
  <a href="screenshots/home.png"><img src="screenshots/home.png" width="226" alt="Сводка с балансом, расходами и кольцевой диаграммой"></a>
  <a href="screenshots/analytics.png"><img src="screenshots/analytics.png" width="226" alt="Аналитика доходов и расходов по месяцам"></a>
  <a href="screenshots/operations.png"><img src="screenshots/operations.png" width="226" alt="Лента операций с категориями, тегами и суммами"></a>
</p>

Экраны приложения сняты на вымышленных данных в мобильном размере в веб-версии Keeper 0.3.4. Ссылка скачивания открывает последний опубликованный релиз.

## Установка и обновления

1. На странице [последнего релиза](https://github.com/Wumurt/keeper-of-the-money-releases/releases/latest) скачайте файл с окончанием `-arm64.apk` из раздела **Assets**.
2. Откройте скачанный APK. Если Android запросит разрешение на установку из этого источника, разрешите её и подтвердите установку.
3. В Keeper откройте **Настройки → Обновления приложения**, введите `Wumurt/keeper-of-the-money-releases` и нажмите **Проверить обновления**. Приложение сохранит адрес. При появлении новой версии нажмите **Скачать и установить**.

## Попробовать на демоданных

В демобэкапе 184 записи, 14 переводов, 6 счетов, 13 категорий, три регулярных платежа и три напоминания. Есть несколько месяцев истории, покупки в EUR, обмен валют и лимиты расходов.

1. Скачайте [keeper-demo.json](demo/keeper-demo.json).
2. На тестовой установке откройте **Настройки → Данные → Импорт и восстановление**.
3. Выберите JSON, проверьте сводку и нажмите **Восстановить**. На главном экране выберите **Ноябрь 2026**, чтобы увидеть данные со скриншотов.

> Восстановление заменяет данные на устройстве. Если вы уже ведёте учёт, сначала экспортируйте полный бэкап. Восстановление доступно вне аккаунта синхронизации.

## Сводка и периоды

В центре главного экрана — общий остаток. Кольцо показывает доли категорий и при прокрутке сворачивается в цветную полоску. Выберите день, неделю, месяц, год или свои даты, отметьте нужные счета и переключитесь к операциям за тот же период.

<details>
<summary>Сводка при прокрутке, календарь и выбор счетов</summary>

<p align="center">
  <a href="screenshots/home-categories.png"><img src="screenshots/home-categories.png" width="226" alt="Доли категорий цветной полоской над списком"></a>
  <a href="screenshots/period.png"><img src="screenshots/period.png" width="226" alt="Календарь произвольного периода"></a>
  <a href="screenshots/account-filter.png"><img src="screenshots/account-filter.png" width="226" alt="Выбор счетов с флажками"></a>
</p>

<p align="center">
  <a href="screenshots/home-operations.png"><img src="screenshots/home-operations.png" width="226" alt="Последние операции в сводке"></a>
  <a href="screenshots/navigation.png"><img src="screenshots/navigation.png" width="226" alt="Боковое меню Keeper"></a>
  <a href="screenshots/home-light.png"><img src="screenshots/home-light.png" width="226" alt="Сводка в светлой теме"></a>
</p>

</details>

## Ввод и поиск операций

Введите сумму на калькуляторе и выберите категорию. Для операции можно указать счёт, дату, исходную валюту, комментарий и теги. Ленту можно сортировать по дате или сумме и уточнять фильтрами.

<details>
<summary>Калькулятор, фильтры и валютная операция</summary>

<p align="center">
  <a href="screenshots/quick-add.png"><img src="screenshots/quick-add.png" width="226" alt="Быстрый ввод расхода с калькулятором"></a>
  <a href="screenshots/operation-filters.png"><img src="screenshots/operation-filters.png" width="226" alt="Фильтры ленты операций"></a>
  <a href="screenshots/operation-currency.png"><img src="screenshots/operation-currency.png" width="226" alt="Детали операции с исходной суммой в евро"></a>
</p>

</details>

## Счета, валюты и аналитика

Ведите карты, наличные и накопления в разных валютах. Счета можно исключать из общей суммы или убирать в архив. В переводе между валютами доступны курс и сумма зачисления. Аналитика сравнивает периоды и показывает доли категорий, средние и крупные операции.

<details>
<summary>Остатки, перевод, отчёт по расходам и курсы</summary>

<p align="center">
  <a href="screenshots/accounts.png"><img src="screenshots/accounts.png" width="226" alt="Счета с остатками в рублях и евро"></a>
  <a href="screenshots/transfer.png"><img src="screenshots/transfer.png" width="226" alt="Межвалютный перевод с калькулятором"></a>
  <a href="screenshots/analytics-expenses.png"><img src="screenshots/analytics-expenses.png" width="226" alt="Отчёт по расходам и категориям"></a>
</p>

<p align="center">
  <a href="screenshots/transfer-history.png"><img src="screenshots/transfer-history.png" width="226" alt="Отдельная история переводов"></a>
  <a href="screenshots/rates.png"><img src="screenshots/rates.png" width="226" alt="Курсы валют и ручное редактирование"></a>
</p>

<p align="center">
  <a href="screenshots/analytics-capital.png"><img src="screenshots/analytics-capital.png" width="226" alt="Динамика капитала и крупные операции"></a>
  <a href="screenshots/analytics-tags.png"><img src="screenshots/analytics-tags.png" width="226" alt="Фильтры аналитики по категориям и тегам"></a>
</p>

</details>

## Категории и автоматизация

Назначайте категории и теги, ставьте месячные лимиты расходов. Запланируйте повторяющиеся переводы, доходы и расходы с автоматической записью или с подтверждением. Напоминания можно настроить на определённое время и дни недели.

<details>
<summary>Лимиты, теги, регулярные платежи и напоминания</summary>

<p align="center">
  <a href="screenshots/categories.png"><img src="screenshots/categories.png" width="226" alt="Категории расходов с месячным лимитом"></a>
  <a href="screenshots/tags.png"><img src="screenshots/tags.png" width="226" alt="Управление тегами операций"></a>
</p>

<p align="center">
  <a href="screenshots/recurring.png"><img src="screenshots/recurring.png" width="226" alt="Правила для регулярных платежей"></a>
  <a href="screenshots/recurring-upcoming.png"><img src="screenshots/recurring-upcoming.png" width="226" alt="Ближайшие платежи с подтверждением"></a>
  <a href="screenshots/reminders.png"><img src="screenshots/reminders.png" width="226" alt="Напоминания по времени и дням недели"></a>
</p>

</details>

## Семья, синхронизация и защита

Учитывайте деньги офлайн на одном устройстве или подключите собственный сервер для синхронизации. Приглашайте близких и настраивайте доступ к каждому счёту. На Android вход можно защитить PIN-кодом и биометрией.

<details>
<summary>Синхронизация, участники семьи и блокировка</summary>

<p align="center">
  <a href="screenshots/sync.png"><img src="screenshots/sync.png" width="226" alt="Состояние синхронизации с тестовым сервером"></a>
  <a href="screenshots/family.png"><img src="screenshots/family.png" width="226" alt="Список участников семьи"></a>
  <a href="screenshots/family-access.png"><img src="screenshots/family-access.png" width="226" alt="Доступ участника к семейному счёту"></a>
</p>

<p align="center">
  <a href="screenshots/lock.png"><img src="screenshots/lock.png" width="226" alt="Экран ввода PIN-кода Keeper"></a>
</p>

</details>

## Данные, интерфейс и обновления

Импортируйте бэкап старого приложения в формате `.mmbackup` или полный бэкап Keeper в JSON. Для отчётов по операциям доступны Excel, PDF и CSV. В настройках можно выбрать тему, масштаб и расположение навигации, а также начало недели и финансового месяца.

<details>
<summary>Импорт, экспорт, внешний вид и GitHub-обновления</summary>

<p align="center">
  <a href="screenshots/import.png"><img src="screenshots/import.png" width="226" alt="Предпросмотр импорта демобэкапа"></a>
  <a href="screenshots/export.png"><img src="screenshots/export.png" width="226" alt="Форматы экспорта и настройки отчёта"></a>
  <a href="screenshots/appearance.png"><img src="screenshots/appearance.png" width="226" alt="Масштаб интерфейса и выбор темы"></a>
</p>

<p align="center">
  <a href="screenshots/advanced.png"><img src="screenshots/advanced.png" width="226" alt="Первый день недели, финансовый месяц и настройки учёта"></a>
  <a href="screenshots/updates.png"><img src="screenshots/updates.png" width="226" alt="Настройка источника обновлений GitHub"></a>
</p>

</details>

### На Android

Чтобы добавить баланс или быстрый ввод на рабочий стол, удерживайте свободное место и откройте **Виджеты → Keeper**. Чтобы сразу записать трату, удерживайте иконку Keeper и выберите **Расход**.

[Все опубликованные версии](https://github.com/Wumurt/keeper-of-the-money-releases/releases)
