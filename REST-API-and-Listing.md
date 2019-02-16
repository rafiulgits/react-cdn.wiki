#### @required react life cycle methods
***

#### fetch raw json data from REST API:
```js
componentDidMount(){

		fetch('https://api')
		.then(response => response.json())
		.then(data => this.setState({ data : data , loaded : true}));
	}

```
#### loaded json data will look like this (this.state.data):
```json 
{
	"data" :
	[
		{"name" : "Rafi","phone" : "0111111"}, 
		{"name" : "Anik","phone" : "01001111"},
		{"name" : "Abir","phone" : "021000"}
	]
}
```

#### catch the actual list from the json
```js
const data = this.state.data.data;
```

#### now data will look like:
```json
[
	{"name" : "Rafi","phone" : "0111111"},
	{"name" : "Anik","phone" : "01001111"},
	{"name" : "Abir","phone" : "021000"}
]
```

#### listing the data:
```js
const l = data.map((item) => <h5>{item.name} : {item.phone}</h5>)
			
return (
	<div>
		<center>{l}</center>
	</div>	
);
```

***
### [Source Code](https://gist.github.com/rafiulgits/5aacdd4965230ba491ebfc4e8d3d42dc)