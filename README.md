# Список AI-сервисов для ZeroBlock с приоритетом Microsoft 365

В файле есть адреса 17 сервисов из группы AI, включая ChatGPT, Claude, Gemini и Copilot. У каждого сервиса свой раздел. [Источник списка — IPList](https://iplist.my-handbook.ru/ru)

## Что даёт список

Список помогает пользоваться AI-сервисами через ZeroBlock и снижает риск сбоев Microsoft 365. Из правил AI выключены адреса, которые могут отправлять рабочий трафик Microsoft через VPN или прокси. Это может помочь, если OneDrive зависает при загрузке файлов, SharePoint открывается с перебоями или возникают проблемы со входом, Outlook, Teams и Power BI.

Другие списки и настройки ZeroBlock тоже могут влиять на работу Microsoft 365. [Адреса Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges)

## Что может работать хуже

- **Microsoft Copilot.** Если он у вас работает только через VPN или прокси, могут возникнуть проблемы со входом или ответами. Основные адреса **GitHub Copilot** оставлены в списке. [Требования Microsoft Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-minimum-requirements-rollout) · [Адреса GitHub Copilot](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)
- **Голос в ChatGPT.** Если ему нужен VPN или прокси, голосовой разговор может не начаться или прерываться. Адреса текстового чата и загрузки файлов оставлены в списке. [Сетевые требования ChatGPT](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

## Как подключить

1. В ZeroBlock снимите галочку **AI** в разделе **Community Lists**.
2. Скопируйте ссылку ниже в **User Lists**.
3. Нажмите **+**, затем **Save & Apply**.

```text
https://raw.githubusercontent.com/yazmann/iplist-ai-zeroblock-for-office365/refs/heads/main/iplist-ai-zeroblock-for-office365.txt
```

Выключенные адреса собраны в конце каждой группы и отмечены знаком `#`. Если редактируете свою копию файла, можно включить нужный адрес, убрав в начале строки знак `#` и пробел. После этого перебои с Microsoft 365 могут вернуться.

Адреса сверены с опубликованными списками Microsoft и могут меняться. [Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges) · [Azure](https://www.microsoft.com/en-us/download/details.aspx?id=56519)
