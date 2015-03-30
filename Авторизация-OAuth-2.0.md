
<a href = "Авторизация"></a>
<h2>Серверная авторизация OAuth 2.0 (Authorization Code Grant Flow):<h2>
<p>Процесс серверной авторизации сайта состоит из 4-х шагов:</p>
<ul>
<li>Открытие диалога авторизации OAuth <code>&lt;<service>&gt;/oauth/authorize?response_type=code&client_id=&lt; APP_ID &gt;&redirect_uri=&lt; REDIRECT_URI&gt;</code><br>( параметр <code>redirect_uri</code> необходимо передавать только если он не указан в настройках приложения );</li>
<li>Разрешение прав доступа;</li>
<li>Получение <strong>code</strong><br>
После успешной авторизации приложения браузер пользователя будет перенаправлен по адресу <strong>REDIRECT_URI.</strong><br>
Код для получения ключа доступа <strong>code</strong> будет передан в GET-параметре на указанный адрес: <code>REDIRECT_URI?code=74ed198f0bc6f9f561ce99b2e3ce727f52cb10b1</code>
</li>
<li>
Получение access_token.<br>
Для получения <strong>access_token</strong> необходимо выполнить POST запрос с Вашего сервера на URL <code>&lt;<service>&gt;/oauth/token</code> с передачей параметров:
<ul>
<li><code>code</code> =  код полученный в предыдущем шаге, </li>
<li><code>client_id</code> = &lt; APP_ID &gt;,</li>
<li><code>client_secret</code> =  секретный ключ приложения,
<li><code>grant_type</code> = <code>authorization_code</code></li>
</ul>
</li>
</ul>
<p>
В результате выполнения данного запроса Ваш сервер получит вновь созданный <strong>access_token</strong>. Вместе с <strong>access_token</strong> серверу возвращается время жизни ключа <strong>expires_in</strong> в секундах, тип токена <strong>token_type</strong>, права доступа <strong>scope</strong> и <strong>refresh_token</strong>.
</p>
<p>
<strong>refresh_token</strong> позволяет получить новый <strong>access_token</strong>. Для этого необходимо послать POST запрос на адрес <code>&lt;<service>&gt;/oauth/token</code> с передачей параметров:
<ul>
<li><code>refresh_token</code> =  полученный ранее <code>refresh_token</code>,</li>
<li><code>client_id</code> = &lt; APP_ID &gt;,</li>
<li><code>client_secret</code> =  секретный ключ приложения,</li>
<li><code>grant_type</code> = <code>refresh_token</code></li>
</ul>
</p>
<p>
В ответ будут получены новый <strong>access_token</strong>, <strong>expires_in</strong>, <strong>token_type</strong>, <strong>scope</strong>.
</p>
<p>
Время  действия <strong>refresh_token</strong> составляет 28 суток,<br>
<strong>code</strong> - 30 секунд,<br>
<strong>access_token</strong>  - один час
</p>
<hr>
<h2>Клиентская авторизация (Implicit Grant Flow):
<h2>
<p>Процесс авторизации приложения состоит из 3-х шагов:</p>
<ul>
<li>Открытие диалога авторизации OAuth <code>&lt;<service>&gt;/oauth/authorize?response_type=token&client_id=&lt; APP_ID &gt;&redirect_uri=&lt; REDIRECT_URI &gt; </code> ( параметр <code>redirect_uri</code> необходимо передавать только если он не указан в настройках приложения )
</li>
<li>Разрешение прав доступа</li>
<li>Получение <strong>access_token</strong></li>
</ul>
<p>
После успешной авторизации приложения браузер пользователя будет перенаправлен по адресу <strong>REDIRECT_URI</strong>, указанному при открытии диалога авторизации. При этом ключ доступа к API <strong>access_token</strong> и другие параметры (expires_in, token_type, scope) будут переданы в URL-фрагменте ссылки:</p>
<p><code>REDIRECT_URI#access_token=5aa34a7dcc2ef93f28aa16d75c3e84654a741ae3&expires_in=3600&token_type=Bearer&scope=cabinet</code>
</p>
<p>Время  действия <strong>access_token</strong> составляет один час</p>