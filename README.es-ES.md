

# Trendyol-Urun-Fiyat-Takip-Bot
[ES] 
Con este bot, puedes verificar en lotes los productos cuyos precios deseas seguir en Trendyol, agregando sus enlaces al archivo links.txt, a intervalos de 10 minutos. Debe ejecutarse continuamente en un servidor remoto.
Si el precio de un producto disminuye, enviará una notificación instantánea al grupo que hayas creado en Telegram, a través del bot que también creaste en Telegram.

Para ello, entramos a la aplicación de Telegram y buscamos el nombre de usuario @BotFather. Mediante el bot verificado que aparece, creamos un nuevo bot con un nombre y usuario que nosotros especifiquemos.
Una vez creado el bot, te proporcionará la información del token del bot; guárdala. Pégala en el lugar correspondiente del archivo bot.py.
Accedemos a esta dirección: https://api.telegram.org/bot<tokeniburayayapistir>/getUpdates, no olvides agregar el token al enlace; después de hacerlo, puedes eliminar los caracteres <>. 
Copiamos nuestro chat id desde la página que se muestra y lo pegamos en el lugar correspondiente del archivo bot.py.
Luego, creamos un nuevo grupo y agregamos este bot recién creado a dicho grupo.

Bibliotecas Requeridas:
- BeautifulSoup4
- Requests

Si tienes Python instalado en tu dispositivo Windows, puedes abrir la línea de comandos e instalarlas ejecutando "pip install beautifulsoup4" y "pip install requests".
