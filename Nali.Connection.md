Объект предназначен для обмена данными между клиентом и сервером посредством **WebSockets**, расширяет объект **Nali** своим методом `query`, делая его доступным из любого места клиентской части приложения

#### Методы

* **query( 'controller.action', params, [ success ], [ failure ] )**
производит запрос к серверу в экшен `action` контроллера `controller`, передает объект параметров. Если на сервере был вызван `trigger_success( params )` - запустит `success` с параметрами `params`, если `trigger_failure`, то выполнится функция `failure`. Колбэки success и failure не являются обязательными агрументами.

#####Практический пример
```ruby
	class UsersController < ApplicationController
		# Users контроллер на стороне сервера
		include Nali::Controller
		
		def online
			# метод контроллера, @params - хэш входящих параметров
			user = User.find @params[ :id ]
			if user.online?
				trigger_success 'yes'
				# вызовем success-callback на стороне клиента 
				# передать можно как строку, так и объект
			else 
				trigger_failure 'no'
				# вызовем failure-callback на стороне клиента 
			end
		end

	end
```
```coffeescript
	# запрос из любого места клиентской части приложения
	@query 'users.online', id: 1, 
		( result ) ->
			console.log result + ', user online'
		( result ) ->
			console.log result + ', user offline'
	# если пользователь онлайн
	# > yes, user online
	# если пользователь оффлайн
	# > no, user offline	
```