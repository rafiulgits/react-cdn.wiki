## [React Official Doc](https://reactjs.org/docs)

## React has two types of components:
 * ### Class Component
 * ### Functional Componet
### `Component name must start with Capital letter`

***
## HTML attributes change in React JS file
Regular HTML | JSX 
---| ---|
`class` | `className`



***
## `HTML Section`
```html
<!DOCTYPE html>
<html>
<head>
	<title>Bootstrap</title>
	<link rel="stylesheet" type="text/css" href="../lib/css/bootstrap.min.css">


</head>
<body>

	<div id="App" style="margin: 50px 0px 0px 50px;">
		
	</div>

	<!-- JQuery and Bootstrap Library -->
	<script type="text/javascript" src="../lib/js/jquery.min.js"></script>
	<script type="text/javascript" src="../lib/js/popper.min.js"></script>
	<script type="text/javascript" src="../lib/js/bootstrap.min.js"></script>

	<!-- React Library -->
	<script type="text/javascript" src="../lib/js/react.min.js"></script>
	<script type="text/javascript" src="../lib/js/react-dom.min.js"></script>
	<script type="text/javascript" src="../lib/js/browser.min.js"></script>
         
        <!-- react scripts -->
	<script type="text/babel" src="src/index.js"></script>

</body>
</html>
```
***
## `React Section`
```js
function greeting(user){
	return 'Hello, '+user.firstName+' '+user.lastName;
}

const me = {
	firstName : 'Rafiul',
	lastName : 'Islam'
};


/*
	react class componet can use for React with CDN
	*** CLASS COMPONENT NAME MUST START WITH CAPITAL LETTER
	
	@interface function that must be implemented
	render() {
		return(
			JSX
		)
	}

	@class constructor
	constructor() {
		
	}
*/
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

/*
	*** FUNCTIONAL COMPONENT MUST START WITH CAPITAL LATTER
*/
function Wel(props){
	return <h4>renderinig from funcational componet</h4>;
}


/*
	return JSX data from function
*/
function fo(args){
	return <h4>rendering from Function</h4>; 
}


/*
	define JSX with a constant variable
*/
const ele = <h4>rendering from another constant element</h4>;


/*
	collection of element that should render on webpage
*/



/*
	function for ReactDOM
*/
function App(){
	const element = (
		<div>
			<h3>{greeting(me)}</h3>
			<h4>{new Date().toLocaleString()} </h4>
			<C/>
			<Wel/>
			{fo()}
			{ele}
			<button className='btn btn-success'>Bootstrap Button</button>
		</div>
	);
	
	ReactDOM.render(element , document.getElementById('App'));
}

// to update the changed things in element
setInterval(App, 1000);

```

***

## `Browser Output`
<kbd>
  <img src="https://i.postimg.cc/BndS69XF/Sketch-1.png">
</kbd>
