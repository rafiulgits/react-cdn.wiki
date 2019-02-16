```js

class Row extends React.Component {

	constructor(props){
		super(props);
		this.state = ({
			show : true
		});

		this.del3 = this.del3.bind(this);
	}

	del1(){
		this.setState({
			show : false
		});
	}

	del2(){
		this.setState({
			show : false
		});
	}

	del3(){
		this.setState({
			show : false
		});
	}


	render() {
		if(this.state.show == false){
			return null;
		}
		return(
			<div>
				<h5>Hello {this.props.name}</h5>
				<button className='btn btn-primary'
				onClick={this.del1.bind(this)}>Remove:1</button>

				<button className='btn btn-danger'
				onClick={() => this.del2()}>Remove:2</button>


				<button className='btn btn-success'
				onClick={this.del3}>Remove:3</button>

			</div>
		);
	}
}


const element = (
	<div>
		<center><b>Event Handling</b></center>
		<Row name='Rafi'/>
		<br/><br/>
		<Row name='Anik'/>
		<br/><br/>
		<Row name='Abir'/>
		<br/><br/>
	</div>
);

ReactDOM.render(element, document.getElementById('eventHandling'));

```