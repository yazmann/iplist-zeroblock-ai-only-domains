# IPList AI для ZeroBlock с приоритетом Microsoft 365

Домены, IPv4, IPv6 и подсети всех 17 сервисов из группы AI в [IPList](https://iplist.my-handbook.ru/ru), включая Copilot. Записи сгруппированы по сервисам.

## Что даёт список

Помогает сохранить стабильную работу Microsoft 365 при включённом ZeroBlock. Правила AI, которые пересекаются с адресами Microsoft, отключены. Это снижает риск сбоев входа в Microsoft 365, синхронизации файлов в OneDrive for Business и SharePoint и доступа к Outlook, Teams и Power BI. На маршрут по-прежнему влияют другие секции ZeroBlock. [Адреса Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges)

## Что может работать хуже

- **Microsoft Copilot.** Часть его доменов и общих адресов входа Microsoft закомментирована. Если вашему Copilot требуется туннель, возможны проблемы с открытием сервиса, входом или ответами. Основные правила для доменов GitHub Copilot остаются активными. [Требования Microsoft Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-minimum-requirements-rollout) · [Адреса GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)
- **ChatGPT.** Правила для доменов чата и загрузки файлов остаются активными. Опубликованные IPv4-адреса голосового режима не покрываются активными IP-правилами этого списка. Если голосу требуется туннель, звонок может не установиться или прерываться. [Сетевые требования ChatGPT](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

## Подключение в ZeroBlock

Отключите встроенный **AI** в **Community Lists**. Скопируйте адрес ниже в **User Lists**, нажмите **+**, затем **Save & Apply**.

```text
https://raw.githubusercontent.com/yazmann/iplist-ai-zeroblock-for-office365/refs/heads/main/iplist-ai-zeroblock-for-office365.txt
```

Потенциально конфликтующие записи помечены комментариями в конце каждой подгруппы. Удалите начальный символ # и пробел, чтобы включить выбранную запись. Раскомментирование может нарушить работу Microsoft 365, OneDrive, SharePoint, Teams, Power BI и других сервисов Microsoft при включённом ZeroBlock.

Сверка выполнена по [Microsoft 365 Worldwide](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges), [Azure Public](https://www.microsoft.com/en-us/download/details.aspx?id=56519), документации Power BI, Fabric и Power Platform и выборочным DNS-ответам. Адреса Microsoft могут меняться.
