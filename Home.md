# Proyecto XNXX Scraper Bot
 Este proyecto es un bot de Telegram que realiza web scraping en el sitio web xnxx.com. El bot puede buscar videos en el sitio web y mostrar metadatos sobre los videos encontrados.
 ## Dependencias
 Este proyecto depende de varias bibliotecas de Python, incluyendo:
 -  `pyrogram` : para interactuar con la API de Telegram.
-  `beautifulsoup4` : para realizar web scraping en xnxx.com.
-  `aiohttp` : para manejar solicitudes HTTP de forma asíncrona.
-  `requests` : para realizar solicitudes HTTP.
 ## Configuración
 El bot necesita varias variables de entorno para funcionar correctamente:
 -  `PORT` : el puerto en el que se ejecuta el servidor web.
-  `NAME_APP` : el nombre de la aplicación.
-  `API_HASH` : el hash de la API de Telegram.
-  `API_ID` : la ID de la API de Telegram.
-  `BOT_TOKEN` : el token del bot de Telegram.
 ## Cómo funciona
 El bot tiene dos funciones principales: buscar videos y mostrar metadatos sobre los videos.
 ### Buscar videos
 Cuando el bot recibe una consulta de búsqueda, realiza web scraping en xnxx.com para encontrar videos que coincidan con la consulta. Los resultados de la búsqueda se devuelven al usuario como enlaces a los videos.
 La función  `scrape_links`  se encarga de realizar el web scraping. Toma una consulta de búsqueda como entrada y devuelve una lista de tuplas, donde cada tupla contiene un enlace a un video, la imagen asociada con el video y el título del video.
 ### Mostrar metadatos
 Cuando el bot recibe un enlace a un video, puede mostrar metadatos sobre el video, como el título, la duración, la resolución y las vistas. Los metadatos se extraen del contenido HTML de la página del video.
 La función  `show_metadata`  se encarga de extraer los metadatos. Toma una URL como entrada y devuelve una cadena que contiene los metadatos extraídos.
 ## Servidor
 El bot se ejecuta en un servidor web utilizando la biblioteca  `aiohttp` . El servidor se inicia llamando a la función  `run_server` , que también inicia el bot de Telegram. Si el bot se está ejecutando en modo de producción, también se inicia una tarea de fondo que mantiene el servidor despierto enviando una solicitud HTTP a sí mismo cada 10 minutos.
 ## Modo de depuración
 El bot tiene un modo de depuración que se puede activar colocando un archivo  `Debug.py`  en el directorio de trabajo. En el modo de depuración, el bot usa variables de entorno definidas en  `Debug.py`  en lugar de las variables de entorno del sistema.