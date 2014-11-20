
> Базовый объект клиентской части, является родителем всех объектов, 
предоставляет методы доступные в любом объекте системы

#### Методы

* **extend( obj )** - создает объект-расширение имеющегося объекта системы, возможно расширение сразу несколькими объектами

##### Практический пример

```coffeescript
	Nali.extend Audio:
		# создаст новый объект-потомок, зарегистрирует его по адресу Nali.Audio
		# при этом Nali будет прототипом Audio, доступ к прототипу осуществляется
		# через двоеточие, т.е. Audio:: равносильно Audio.prototype и равно Nali
    
		extension: ->
			# этот метод выполнится после регистрации нового расширения, а также
			# будет выполняться при регистрации дочерних от текущего расширений
			# всегда выполняется в контексте регистрируемого расширения
			console.log 'Регистрация расширения ' + @_name
			# @_name - имя расширения, в данном случае Audio
			# определено в каждом объекте

		initialize: ->
			# этот метод выполнится после extension только у этого расширения
			console.log 'Инициализация ' + @_name + ', прототип ' + @::_name

		cloning: ->
			# этот метод выполнится при клонировании расширения
			# будет выполняться при клонировании дочерних расширений
			# всегда выполняется в контексте клона
			console.log 'Клонирование расширения ' + @_name
      

	Nali.Audio.extend 
		# так можно зарегистрировать два и более расширений

		Playlist:
			# создаст новый объект-потомок от Nali.Audio, 
			# зарегистрирует его по адресу Nali.Audio.Playlist
			extension: ->
				console.log 'Расширение ' + @_name + ' зарегистрировано '

			initialize: ->
				console.log 'Инициализация ' + @_name + ', прототип ' + @::_name

			cloning: ->
				console.log 'Расширение ' + @_name + ' клонировано '
        
			sort: ->
				# какой-то метод расширения
        
		Player:
			# создаст новый объект-потомок от Nali.Audio, 
			# зарегистрирует его по адресу Nali.Audio.Player
			extension: ->
				console.log 'Расширение ' + @_name + ' зарегистрировано '

			initialize: ->
				console.log 'Инициализация ' + @_name + ', прототип ' + @::_name

			cloning: ->
				console.log 'Расширение ' + @_name + ' клонировано '
        
			play: ->
				# какой-то метод расширения
        
  # При старте приложения в консоли мы увидим:
  # > Регистрация расширения Audio
  # > Инициализация Audio, прототип Nali
  # > Регистрация расширения Playlist - метод extension объекта Audio
  # > Расширение Playlist зарегистрировано - метод extension самого Playlist
  # > Инициализация Playlist, прототип Audio
  # > Регистрация расширения Player - метод extension объекта Audio
  # > Расширение Player зарегистрировано - метод extension самого Player
  # > Инициализация Player, прототип Audio
  
  Nali.Audio.clone()
  
  # После клонирования расширения:
  # > Клонирование расширения Audio
  
  Nali.Audio.Playlist.clone()
  
  # После клонирования расширения:
  # > Клонирование расширения Playlist - метод cloning объекта Audio
  # > Расширение Playlist клонировано - метод cloning самого Playlist
  
  Nali.Audio.Player.clone()
  
  # После клонирования расширения:
  # > Клонирование расширения Player - метод cloning объекта Audio
  # > Расширение Player клонировано - метод cloning самого PLayer
```
Методы `extension`, `initialize` и `cloning` не обязательны и запускаются только если они существуют.
Такая схема запуска позволяет безболезненно переопределять их в дочерних расширениях не заботясь о вызове "super" - одноименного родительского метода. 

 ***

* **expand( params )** - расширяет любой существующий объект системы, переопределяет имеющиеся, либо добавляет новые свойства и методы 

##### Практический пример

```coffeescript
	Nali.Audio.Player.expand 
		# расширим объект Nali.Audio.Player 
		mixMode: false
			# добавим новое свойство
		play: ->
			# переопределим существующий метод play
		pause: ->
			# добавим новый метод
```

***

* **clone( params )** - создает клон объекта с необходимыми свойствами и методами, запускает методы `cloning`, по порядку, начиная с Nali, в контексте нового клона

##### Практический пример
```coffeescript
	list = Nali.Audio.Playlist.clone
		# создадим клон объекта Nali.Audio.Playlist
		# при этом Nali.Audio.Playlist будет прототипом созданного клона,
		# а значит внутри него будет доступен метод @sort() из примера выше
		records: [ '1.mp3', '2.mp3', '3.mp3' ]
		# определим новое свойство

	console.log list._name, list.records, list:: is Nali.Audio.Playlist
	# Лог консоли:
	# > Клонирование расширения Playlist - метод cloning объекта Audio
	# > Расширение Playlist клонировано - метод cloning самого Playlist
	# > 'Playlist', [ '1.mp3', '2.mp3', '3.mp3' ], true
```

***

* **childOf( parent )** - проверяет является ли объект системы потомком другого объекта, принимает как сам объект-родитель, так и его имя, возвращает true или false

##### Практический пример
```coffeescript
	list = Nali.Audio.Playlist.clone()
	console.log list.childOf 'Playlist'
	# > true
	console.log list.childOf 'Audio'
	# > true
	console.log list.childOf 'Nali'
	# > true
	console.log list.childOf Nali.Audio.Playlist
	# > true
	console.log list.childOf Nali.Audio
	# > true
	console.log list.childOf Nali
	# > true
	console.log list.childOf 'Controller'
	# > false
	console.log list.childOf Nali.Controller
	# > false
	console.log Nali.Controller.childOf Nali
	# > true
```

***

* **copy( obj )** - создает копию объекта, копирует только собственные свойства и методы

##### Практический пример
```coffeescript
	obj  = name: 'Rabbit', speed: 10
	copy = Nali.copy obj
	console.log copy, obj is copy
	# > { name: 'Rabbit', speed: 10 }, false
```

***

* **getter( property, callback )** - устанавливает функцию getter, обертка вокруг \__defineGetter__
* **setter( property, callback )** - устанавливает функцию setter, обертка вокруг \__defineSetter__

##### Практический пример
```coffeescript
	Nali.extend Photo: 
  
		_opacity: 1

		cloning: ->
			@getter 'opacity', => @_opacity
			@setter 'opacity', ( @_opacity ) => 

	photo = Nali.Photo.clone()
	console.log photo.opacity
	# > 1
	photo.opacity = 0.5
	console.log photo.opacity
	# > 0.5
```

***

* **access( obj )** - устанавливает getter'ы и setter'ы к собственным свойствам какого либо объекта

##### Практический пример
```coffeescript
	Nali.extend Photo: 

		cloning: ->
			@access @attributes

	photo = Nali.Photo.clone attributes: size: '200x300', format: 'jpg'
	console.log photo.size
	# > '200x300'
	console.log photo.format
	# > 'jpg'
```

***

* **subscribe( observer, event, callback )** - подписывает объект системы на событие своего объекта
* **subscribeTo( observable, event, callback )** - подписывает свой объект на событие другого объекта системы (тот же subscribe только наоборот)
* **subscribeOne( observer, event, callback )** - тоже же subscribe только сработает один раз
* **subscribeOneTo( observer, event, callback )** - тоже же subscribeTo только сработает один раз
* **unsubscribe( observer, [ event ] )** - отписывает объект системы от события своего объекта, если параметр event не определен, то отпишет  от всех событий	
* **unsubscribeFrom( observable, [ event ] )** - отписывает свой объект от события другого объекта системы, если параметр event не определен, то отпишет  от всех событий (тот же unsubscribe только наоборот) 
* **unsubscribeAll( [ event ] )** - отписывает от своего объекта все объекты, наблюдающие за событием event, если параметр event не определен, то отпишет всех наблюдателей от всех событий
* **unsubscribeFromAll( [ event ] )** - отписывает свой объект от события event наблюдаемых объектов, если параметр event неуказан отпишет от всех событий всех объектов
* **trigger( event, args... )** - вызывает срабатывание события event у всех наблюдателей, в обработчики первым параметром передается наблюдаемый объект (тот, который вызывает trigger) затем args..., обработчики событий всегда вызываются в контексте наблюдателя


##### Практический пример
```coffeescript
	Nali.extend 
    
		Rabbit: 
			ran: ( direction ) ->
				console.log 'Rabbit ran'
				@trigger 'ran', ( new Date ), direction
				@stop()
			stop: ->
				console.log 'Rabbit stopped'
				@trigger 'stop'

		Wolf: 
			onRabbitRan: ( rabbit, startTime, direction ) ->
				console.log 'Rabbit start time: ' + startTime
				console.log 'Rabbit speed: ' + rabbit.speed
				console.log 'Rabbit direction: ' + direction
				@ran()
			onRabbitStop: ->
				console.log 'Wolf stopped'
			ran: ->
				console.log 'Wolf ran'

	rabbit = Nali.Rabbit.clone speed: 10
	wolf   = Nali.Wolf.clone()
	rabbit.ran 'north'
	# > 'Rabbit ran'
	# > 'Rabbit stopped'
	rabbit.subscribe wolf, 'ran', wolf.onRabbitRun
	rabbit.ran 'west'
	# > 'Rabbit ran'
	# > 'Rabbit start time: Sat Nov 01 2014 19:21:02 GMT+0300 (MSK) '
	# > 'Rabbit speed: 10'
	# > 'Rabbit direction: west'
	# > 'Wolf ran'
	# > 'Rabbit stopped'
	wolf.subscribeTo rabbit, 'stop', wolf.onRabbitStop
	rabbit.ran 'east'
	# > 'Rabbit ran'
	# > 'Rabbit start time: Sat Nov 01 2014 19:21:02 GMT+0300 (MSK) '
	# > 'Rabbit speed: 10'
	# > 'Rabbit direction: east'
	# > 'Wolf ran'
	# > 'Rabbit stopped'
	# > 'Wolf stopped'
	rabbit.unsubscribe wolf, 'ran'
	rabbit.ran 'north'
	# > 'Rabbit ran'
	# > 'Rabbit stopped'
	# > 'Wolf stopped'
	wolf.unsubscribeFrom rabbit, 'stop'
	rabbit.ran 'south'
	# > 'Rabbit ran'
	# > 'Rabbit stopped'
```
***
Все вышеперечисленные методы доступны в любом объекте, родителем или прародителем которого является объект Nali









