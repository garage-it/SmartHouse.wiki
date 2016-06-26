Scripts let define programmable behaviour of the system. You can activate devices and receive their current statuses.

First of all you'll need to fetch needed api of some version (currently available version is `0.0.1`)

```js
SMART_HOUSE
    .get_api('0.0.1')
    .then(handle);

function handle(api){
    console.log(api.version); // -> '0.0.1'
}
```

Now we can extend our `handler` function to add behaviour

Lets turn **ON** a light-emitting diode, which has id `light-diode`

```js
// ...

function handle(api){
    api.device.get('light-diode').send('ON');
}
```

and turn it **OFF** in a second

```js
// ...

function handle(api){
	var lightDiode = api.device.get('light-diode');
	lightDiode.send('ON');

	setTimeout(function(){
		lightDiode.send('OFF');
    }, 1000);
}
```

At this point two messages should appear in MQTT broker:

first

`/smart-home/in/light-diode`  `ON`

and in a second

`/smart-home/in/light-diode`  `OFF`

Now lets subscribe for changes from a temperature sensor, named `in-house-temperature`


```js
// ...

function handle(api){
    api.on('message', ['in-house-temperature'], function(){
        var in_house_temperature = api.device.get('in-house-temperature');

        if (in_house_temperature.value > 25) {
          console.log('it`s HOT');
        }

        if (in_house_temperature.value < 15) {
          console.log('it`s COLD');
        }

    });
}
```