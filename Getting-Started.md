## [React Official Doc](https://reactjs.org/docs)
***
### How react works:

<kbd>
<img src='https://i.postimg.cc/8CFCB2Kp/re.jpg'>
</kbd>

**HTML div (index.html)**
```html
<div id="App">
		
</div>
```

**define the element (index.js)**
```js
const element = <h1>Hello World</h1>;
```

**ReactDOM rendering (index.js)**
```js
ReactDOM.render(element , document.getElementById('App'));
```
***

**React has two types of components:**
 * Class Component
 * Functional Component

**_Component name must start with capital letter_**

#### class component:
class component has an interface function `render()`
```js
class C extends React.Component {
	// interface method
	render() {
		return (
			<div>
				<h4>rendering from class component</h4>
			</div>
		);
	}
}
```


#### functional component:
```js
function Wel(props){
	return <h4>renderinig from funcational componet</h4>;
}
```

***
#### HTML attributes and tags changed in React JS file
Regular HTML | JSX 
---| ---|
attribute `class` | attribute `className`
composite word(eg): `onclick`, `onsubmit` | composite word(eg): `onClick` `onSubmit`
no closing tags (eg): `<br>`, `<input>`| no closing tags (eg): `<br/>`, `<input/>`


***
### [Source Code](https://gist.github.com/rafiulgits/7ff12561b0752ed812f6f203f14ff597)
### `Browser Output`
<kbd>
  <img src="https://i.postimg.cc/BndS69XF/Sketch-1.png">
</kbd>
