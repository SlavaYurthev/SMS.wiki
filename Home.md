* [In English](https://github.com/SlavaYurthev/SMS/wiki#sms-smsclub)
* [На русском](https://github.com/SlavaYurthev/SMS/wiki#%D0%A1%D0%9C%D0%A1-smsclub)

***

## SMS (SMSCLUB)

For usage, after installation need to setup variables.

### Variables

Go to the SY->SMS->Variables, press on "Add new Variable" and:

* Choose the model
* Choose the name
* Choose the code (will be like {{var code}})
* Select the path (child objects exploded by "/" for example shipping_address/firstname)

[Paths list by default](https://github.com/SlavaYurthev/SMS/wiki/Variables)

After that step you can use variables in your templates (like `{{var code_of_variable}}`), and send messages by automaticaly and half-automaticaly mode.

***

## СМС (SMSCLUB)

### Установка

* Распаковать архив в корневую директорию или установить при помощи Magento Connect
* Ввести Имя пользователя и Токен в настройках
* Установить Имя Отправителя (Поддерживаются альфа-имена)
* Установить Код Страны отправителя

### Переменные

Для того что бы в шаблонах использовать переменные типа {{var variable}} их надо создать в `Меню->SY->СМС->Переменные`

* Выбрать Модель
* Выбрать Название
* Выбрать Код (будет доступен в качестве {{var код}})
* Указать Путь - относительно модели (дочерние элементы разделяются "/" например shipping_address/firstname)

[Список путей по-умолчанию](https://github.com/SlavaYurthev/SMS/wiki/Variables)

### Шаблоны

`Меню->SY->СМС->Шаблоны`

### Использование

После создания шаблонов они станут доступны в свойственных им секциям, например для модели "Заказов" они появятся в заказах, где после выбора шаблона ваши переменные будут автоматически заменены на данные из заказа.

Так же возможна прямая отправка сообщений из `Меню->SY->СМС->Канал`

### Поддержка моделей

* Заказы (sales/order)

***

Enjoy.