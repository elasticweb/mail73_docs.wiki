Список записей для DNS зоны домена:

>TXT	_dmarc	"v=DMARC1; p=reject"

> TXT	site.ru.	"v=spf1 a mx ip4:IP_СЕРВЕРА ~all"

>CNAME	smtp	mail.site.ru.

>CNAME	imap	mail.site.ru.

>A	    mx	    IP_СЕРВЕРА

>A	    mail    IP_СЕРВЕРА

DKIM Запись настраивается индивидуально, на основе сгенерированного ключа. Изменение DNS записей вступает в силу в течение 8-24 часов. 

