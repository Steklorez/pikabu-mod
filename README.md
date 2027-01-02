# «Вернём Пикабу величие» — мод приложения Пикабу для Android

Неофициальная модификация приложения Пикабу: без рекламы, с чёрной темой, точным рейтингом и настройкой почти всего,
что видно на экране. Собирается из официального APK, меняется только оформление и поведение страниц.

**[Скачать последнюю версию](https://github.com/Steklorez/pikabu-mod/releases/latest)** · [все версии](https://github.com/Steklorez/pikabu-mod/releases)

![](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=90&section=header)

### ☕ Нравится мод? Поблагодарите за развитие проекта — разовым донатом или подпиской

[![ЮMoney](https://img.shields.io/badge/%D0%AEMoney-Donate-8B3FFD?style=for-the-badge)](https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Donate-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/I3I0273OYI)
[![Boosty](https://img.shields.io/badge/Boosty-Donate-F15F2C?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/steklorez)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Steklorez)

<a href="https://yoomoney.ru/quickpay/confirm?billNumber=1M6C3GP143H.261215&quickpay-form=button"><img src=".github/support/qr-yoomoney.png" width="140" alt="ЮMoney QR"></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://ko-fi.com/I3I0273OYI"><img src=".github/support/qr-kofi.png" width="140" alt="Ko-fi QR"></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://boosty.to/steklorez"><img src=".github/support/qr-boosty.png" width="140" alt="Boosty QR"></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/sponsors/Steklorez"><img src=".github/support/qr-github.png" width="140" alt="GitHub Sponsors QR"></a>

![](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=60&section=footer)

## Что умеет

- **Меньше рекламы и мусора** в ленте и в постах.
- **Чёрная AMOLED-тема**, размеры текста и кнопок.
- **Рейтинг** в привычном виде.
- **Вкладки и нижняя панель** настраиваются под себя.
- **Свои фильтры**: скрыть то, что мешает именно вам.
- **Обновления** прямо из приложения, старые версии доступны списком.

Все настройки лежат в блоке «Мод»: фильтр ленты (иконка с ползунками слева от «Горячее»). Фильтры и обновления — в профиле.

## Установка

1. Скачайте APK из [последнего релиза](https://github.com/Steklorez/pikabu-mod/releases/latest).
2. Если стоит официальный Пикабу или другой мод, сначала удалите его: подписи разные, поверх не встанет. После установки войдите заново.
3. Play Protect может написать «небезопасное приложение». Это из-за подписи: мод подписан своим ключом, а не ключом Пикабу. Нажмите «Всё равно установить», если доверяете.

Следующие версии этого мода ставятся поверх, настройки и вход сохраняются. Вход через Яндекс работает.

## Обновление и откат

Мод раз в двое суток читает файл [`versions.json`](versions.json) из этого репозитория. Вышла новая версия — над лентой
появится зелёная метка «↑ 1.x», а в профиле — плашка «Вышла версия …» со списком изменений и кнопкой «Обновить». Там же «Все версии»: любую можно поставить
поверх текущей, в том числе более старую (в пределах одной версии самого Пикабу).

Android ставит обновление, только если оно подписано тем же ключом, что и установленный мод. Подменить APK по дороге
нельзя: система такой файл не примет. Контрольная сумма SHA-256 каждого файла записана в `versions.json`.

## Правила скрытия

Правила скрытия обновляются сами, без новой версии приложения.

Свой список правил можно вести так же: файл того же вида на GitHub или своём сайте, в моде «Фильтры мода» → «Добавить список» →
подписка по ссылке.

## Вопросы и ошибки

Пишите в [Issues](https://github.com/Steklorez/pikabu-mod/issues): пролезла реклама (приложите ссылку на пост), что-то
скрылось лишнее, что-то сломалось после обновления Пикабу.

Проект не связан с Пикабу. Все права на приложение и товарные знаки принадлежат их владельцам.
