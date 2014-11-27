Базовый объект клиентской части, является родителем всех объектов, предоставляет методы доступные в любом объекте системы:

* **`extend( obj )`** 
создает объект-расширение имеющегося объекта системы, возможно расширение сразу несколькими объектами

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

* **`expand( params )`**
расширяет любой существующий объект системы, переопределяет имеющиеся, либо добавляет новые свойства и методы 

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

* **`clone( params )`** 
создает клон объекта с необходимыми свойствами и методами, запускает методы `cloning`, по порядку, начиная с Nali, в контексте нового клона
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

* **`childOf( parent )`**
проверяет является ли объект системы потомком другого объекта, принимает как сам объект-родитель, так и его имя, возвращает true или false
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

* **`copy( obj )`** 
создает копию объекта, копирует только собственные свойства и методы

```coffeescript
	obj  = name: 'Rabbit', speed: 10
	copy = Nali.copy obj
	console.log copy, obj is copy
	# > { name: 'Rabbit', speed: 10 }, false
```

* **`getter( property, callback )`** 
устанавливает функцию getter, обертка вокруг `__defineGetter__`
* **`setter( property, callback )`** 
устанавливает функцию setter, обертка вокруг `__defineSetter__`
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

* **`access( obj )`**
устанавливает getter'ы и setter'ы к собственным свойствам какого либо объекта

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

Все вышеперечисленные методы доступны в любом объекте, родителем или прародителем которого является объект Nali