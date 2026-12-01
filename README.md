# IPList для ZeroBlock — AI и Microsoft 365

Оба списка охватывают все 17 сервисов из группы AI, включая ChatGPT, Claude, Gemini и Copilot. У каждого сервиса свой раздел. [Источник списка — IPList](https://iplist.my-handbook.ru/ru)

## Что даёт список

Список помогает пользоваться AI-сервисами через ZeroBlock и снижает риск сбоев Microsoft 365. Из правил AI выключены адреса, которые могут отправлять рабочий трафик Microsoft через VPN или прокси. Это может помочь, если OneDrive зависает при загрузке файлов, SharePoint открывается с перебоями или возникают проблемы со входом, Outlook, Teams и Power BI.

Другие списки и настройки ZeroBlock тоже могут влиять на работу Microsoft 365. [Адреса Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges)

## Что может работать хуже

- **Microsoft Copilot.** Если он у вас работает только через VPN или прокси, могут возникнуть проблемы со входом или ответами. Основные адреса **GitHub Copilot** оставлены в списке. [Требования Microsoft Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-minimum-requirements-rollout) · [Адреса GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)
- **Голос в ChatGPT.** Если ему нужен VPN или прокси, голосовой разговор может не начаться или прерываться. Адреса текстового чата и загрузки файлов оставлены в списке. [Сетевые требования ChatGPT](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

## Как подключить

1. В ZeroBlock снимите галочку **AI** в разделе **Community Lists**.
2. Выберите один вариант ниже и скопируйте его ссылку в **User Lists**. Для проверки варианта только с доменами уберите из этого поля ссылку на полный AI-список.
3. Нажмите **+**, затем **Save & Apply**.

### Только домены

Домены всех 17 AI-сервисов. В файле нет IPv4, IPv6 и подсетей. Домены, которые могут мешать Microsoft 365, отмечены знаком `#`.

```text
https://raw.githubusercontent.com/yazmann/iplist-zeroblock-ai-only-domains/refs/heads/main/d.txt
```

Этот TXT содержит по одному домену на строку. Прямая ссылка открывается без перенаправления. Те же домены доступны в [JSON](https://raw.githubusercontent.com/yazmann/iplist-zeroblock-ai-only-domains/refs/heads/main/d.json) и [TXT в формате AdGuard (`||example.com^`)](https://raw.githubusercontent.com/yazmann/iplist-zeroblock-ai-only-domains/main/d-adguard.txt). Для **User Lists** выберите один вариант.

Если роутер не может скачать список, откройте TXT, скопируйте его содержимое и вставьте в **User Domains Input → Text**. Уберите ссылку на доменный список из **User Lists** на время этой проверки. [Список с группами и пояснениями](./ai-only-domains.txt)

Этот вариант уменьшает риск, что трафик Apple, Google Play или других сервисов попадёт в туннель из-за общей подсети. Некоторые функции AI могут работать хуже, если подключаются напрямую по IP.

### Полный список

Домены, IPv4, IPv6 и подсети. Записи, которые могут мешать Microsoft 365, отмечены знаком `#`.

```text
https://raw.githubusercontent.com/yazmann/iplist-zeroblock-ai-only-domains/main/ai.txt
```

В полном и сгруппированном файлах выключенные адреса собраны в конце каждой группы и отмечены знаком `#`. Если редактируете свою копию файла, можно включить нужный адрес, убрав в начале строки знак `#` и пробел. После этого перебои с Microsoft 365 могут вернуться.

Адреса сверены с опубликованными списками Microsoft и могут меняться. [Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges) · [Azure](https://www.microsoft.com/en-us/download/details.aspx?id=56519)
